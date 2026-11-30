# Cleaning task execution order

This sequence starts at `CleaningTaskService.start()` and follows the route from the assigned dock through the cleaning rings and map center, then back to the dock.

```mermaid
sequenceDiagram
    autonumber
    participant Task as CleaningTaskService
    participant Plan as CleaningPathService
    participant Action as RobotActionService
    participant Layout as CleaningPathRepository
    participant Store as RobotCommandStore (Redis)
    participant Realtime as RobotActionRealtimePublisher
    participant Queue as RobotActionTopic (RabbitMQ)
    participant MQTT as RobotActionMqttGateway
    participant Robot

    Task->>Task: start() checks RBAC and active group
    Task->>Action: ensure_cleaning_task_can_start()
    Task->>Plan: plan_for_robot()
    Plan->>Layout: _load_layout() calls layout()
    Plan->>Store: position() for each map robot
    Plan->>Plan: _require_docked_start() then plan_cleaning_path()
    Plan-->>Task: Planned route, layout signature, and starting position record
    Task->>Task: build_cleaning_moves() compiles cardinal moves
    Task->>Action: start_cleaning_task()
    Action->>Action: ensure_cleaning_task_can_start() then _build_cleaning_command()
    Action->>Store: reserve_task() saves the route and first command atomically
    Action->>Queue: publish_command() for the first move
    Action-->>Task: CleaningTaskInfo
    Note over Action,Queue: The RabbitMQ consumer processes the queued command asynchronously.

    loop Each due movement attempt
        Queue->>Action: _handle_command() routes to process_command()
        Action->>Action: _validate_active_command() then _command_is_due()
        Action->>Action: _dispatch_cleaning_move() starts a scoped transaction
        Action->>Layout: lock_for_dispatch() then layout()
        Action->>Action: _dispatch_locked_cleaning_move() checks the saved layout signature
        Action->>Store: _check_movement_occupancy() calls peer_state() for occupancy
        alt Movement segment is blocked
            Action->>Store: _defer_cleaning_move() calls transition_task()
            Note over Action,Store: WAITING_OCCUPANCY schedules another check in 10 seconds.<br/>An occupied segment after five retries ends the task as FAILED.
        else Movement segment is clear
            Action->>Store: dispatch_robot_command() claims AWAITING_ACK via transition_task()
            Action->>MQTT: publish_command() while the map lock is held
            MQTT-)Robot: pleco/robots/{robot_id}/commands
            Action->>Store: mark_dispatched() if the same attempt is still active
            Robot-)MQTT: Execution ACK on pleco/robots/{robot_id}/acks
            MQTT->>Store: handle_message() checks active()
            MQTT->>Queue: publish_ack()
            Queue->>Action: _handle_ack() routes to _process_movement_ack()
            Action->>Action: _validate_active_command() then _process_cleaning_ack()
            alt Positive ACK with moves remaining
                Action->>Store: get_task_move() loads the next move
                Action->>Action: _build_cleaning_command() sets the next due time
                Action->>Store: transition_task() confirms position, queues the successor, and sets task to WAITING_INTERVAL
            else Positive ACK for the final move
                Action->>Store: transition_task() confirms position, marks SUCCEEDED, and releases the robot
            else Negative execution ACK
                Action->>Store: _finish_command() marks FAILED and releases the robot
            end
            opt Confirmed position committed
                Action->>Realtime: publish position to the map room
            end
        end
        opt Another check or move is due
            Action->>Store: run_reconciler() calls reconcile_robot() to check the active command
            Action->>Queue: publish_command() for the due command
        end
    end
```

`run_reconciler()` scans once per second. A successful intermediate ACK schedules the next move ten seconds later. For endpoint details and rollout instructions, see [Robot cleaning commands](ROBOT_ACTIONS.md#cleaning-tasks).
