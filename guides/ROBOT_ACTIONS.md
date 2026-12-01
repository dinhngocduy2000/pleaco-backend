# Robot cleaning commands

Commands follow the existing Router → Handler → Service → Repository boundaries.
`RobotActionTopic` extends the existing `Topic` abstraction and uses the durable
RabbitMQ **topic** exchange `pleco.robot.actions`. MQTT transport does not perform
database queries or calculate positions.

## API

Members, moderators, admins, and owners may submit commands for robots belonging
to their active group. Guests retain read access within their active group.

`POST /api/v1/bots/{bot_id}/commands` returns HTTP 202 and the existing
`BaseResponse` envelope containing the command ID, action, attempt, status,
timestamps, deadline, and optional failure reason. Example request:

```json
{
  "action": {
    "type": "CLEANING",
    "is_start": true,
    "is_finish": false,
    "direction": "NORTH",
    "distance": "1m"
  }
}
```

`type` and `distance` default to `CLEANING` and `1m`. Both flags and direction
are required. Flags are metadata only. Distances must be positive decimal meter
strings, at most 64 characters; `0.5m` is valid, `0m`, `1km`, `.5m`, and numeric
JSON values are invalid. Unknown fields and coerced booleans are rejected.

Read status using `GET /api/v1/bots/{bot_id}/commands/{command_id}`. Read confirmed
position using `GET /api/v1/bots/{bot_id}/position`; its `data` is null when no
valid cached position exists. Command records expire after 12 hours.

Only one command may be pending per robot. Busy, offline, or stale submissions
return 409. An unknown or other-group robot returns 404. Missing map/origin or
an out-of-bounds movement returns 400. Liveness verification failure returns 503.

### Cleaning tasks

Starting a cleaning task and reading its progress require Member access or higher in the active group.

`POST /api/v1/maps/{map_id}/cleaning-tasks` accepts `{"robot_id": "<uuid>"}`
and returns HTTP 202 with a task ID and progress. The robot must be online,
assigned to the map, and start inside its assigned dock. If its Redis position
is absent, the planner assumes it is at the assigned dock centroid. The same
fallback applies to peers without saved positions or unconfirmed movements.
Heartbeats establish liveness only. An assumed origin carries no physical
verification, and an unconfirmed movement still blocks a replacement command.
The task follows the rings, travels to the center, and returns to the dock.

`GET /api/v1/maps/{map_id}/cleaning-tasks/{task_id}` returns the status,
completed and total moves, next waypoint, next check time, occupancy retries,
and terminal reason. Active states are `QUEUED`, `WAITING_INTERVAL`,
`WAITING_OCCUPANCY`, and `AWAITING_ACK`. Terminal states are `SUCCEEDED`,
`FAILED`, `CANCELLED`, and `TIMED_OUT`. Terminal records expire after 12 hours.

The worker uses `CLEANING_STEP_INTERVAL_SECONDS` (default 10) between
confirmed movements and occupancy checks. A blocked movement fails after
`CLEANING_OCCUPANCY_RETRIES` (default 5) unsuccessful retries. Cleaning
moves check peer positions and movement reservations. Ordinary moves check
active cleaning tasks and unconfirmed movement reservations. A cleaning move takes a shared map lock through MQTT
publication so a layout edit cannot commit between validation and send. The
worker checks the layout again before each subsequent move.

### Deployment

`CLEANING_TASKS_ENABLED` defaults to `false`. Enable admission only after every
robot-action worker is upgraded. The current device contract has no absolute
position or docking report. A movement ACK can extend verification only from
an already verified origin. Plan previews remain available while admission
is disabled. Before downgrading any worker, disable admission and wait for all
active tasks to reach a terminal state.

Redis stores one non-expiring unconfirmed movement reservation per affected
robot. Use a Redis eviction policy that preserves non-expiring keys, such as
the repository's `volatile-lru` configuration. A reservation can remain until
independent evidence is available, so include unresolved robots when sizing Redis.

## Shared MQTT contract

Commands go to `pleco/robots/{robot_id}/commands`; acknowledgements return through
`pleco/robots/{robot_id}/acks`. Both use QoS 1, with retain disabled.

```json
{
  "robot_id": "14e845d7-a98b-4fea-bfee-56938b435b32",
  "command_id": "c91d7624-b54d-4154-bc84-0dc313bce5d4",
  "attempt": 1,
  "action": {
    "type": "CLEANING",
    "is_start": true,
    "is_finish": false,
    "direction": "NORTH",
    "distance": "1m"
  }
}
```

The robot echoes the complete envelope with a top-level boolean `ack`. A true
ACK means execution succeeded, rather than merely confirming receipt. MQTT
PUBACK and RabbitMQ publisher confirms mean transport delivery only.

The simulator waits 20 seconds before producing its result. It deduplicates by
`(command_id, attempt)`. Topic/payload robot identity, action content, command ID,
attempt, ownership/map, and active deadline are validated by the backend. Unknown
and duplicate ACKs are ignored. A late positive ACK can confirm the position
only when it matches the saved movement from a verified origin, map ownership
still matches, and no replacement command exists. The task stays terminal.

## Queue and recovery behavior

The exchange `pleco.robot.actions` has two durable queues shared across robots.
`pleaco-backend.robot-actions.commands` binds `robot.*.command`, and
`pleaco-backend.robot-actions.acks` binds `robot.*.ack`. Prefetch is 1 and
RabbitMQ single-active-consumer serializes processing within each queue. MQTT or
RabbitMQ command-transport startup failure does not prevent authentication and
HTTP routes from initializing. Setup retries every five seconds with a bounded
attempt; successful subscriptions survive partial failure, so retries only create
missing subscriptions. Shutdown cancels and awaits setup and reconciliation before
stopping MQTT and closing RabbitMQ.

Each queue has a `.retry` queue with a five-second delay, a `.dlq` for exhausted
messages, and a `.dlx` exchange. Transport retries keep the same robot command
and attempt.

A negative ACK on an individual command permits three retries after the first send (attempts 1–4).
Each retry must pass the same online check. Four negative ACKs mark the command
FAILED, without changing position. Only another explicit submission starts new
work with a new command ID. A negative ACK on a cleaning-task step fails the task.

`ROBOT_COMMAND_TIMEOUT_SECONDS` defaults to 60 seconds. It bounds queued dispatch
and each ACK wait. No ACK timeout causes a robot-action retry. Accepted offline
events or expired heartbeat freshness cancel pending commands; reconnect does
not automatically resume them. Readback states are QUEUED, AWAITING_ACK,
SUCCEEDED, FAILED, TIMED_OUT, and CANCELLED.
If the active movement ends without execution confirmation, its Redis
reservation continues to protect peer movements and block commands for that robot.

Redis stores command intent and per-attempt MQTT-publication markers. A
one-second reconciler restores eligible unexpired queue intent after publication
failure or restart. A crash between storing dispatch intent and confirming MQTT
publication may republish the **same** attempt; simulator deduplication makes
this safe. A confirmed send awaiting ACK is not resent by the reconciler.

The long-lived MQTT client receives acknowledgements only. Each command dispatch
uses a disposable QoS1 publisher with automatic reconnect disabled and a manual
network loop. DNS, connection, and PUBACK waiting share one timeout bounded by the
command's existing deadline and `RABBITMQ_PUBLISH_TIMEOUT`. Resolved-address
fallback is allowed only before publishing, with a fresh client for each address.
Failure, timeout, cancellation, and shutdown close the publisher socket before
disconnecting and await its worker's termination. A buffered movement cannot be
flushed by cleanup or replayed by a future client reconnect. Any later transport
retry returns through service identity, liveness, and deadline checks. This cannot
retract a command already delivered to the robot; device-enforced execution expiry
would require an additional wire contract.

Redis command transitions use full-record compare-and-swap and validate deadlines
against Redis time. Positive ACK acceptance, coordinate write, and reservation
release are atomic. Redis failures fail closed. Redis eviction/data loss can end
the available command history; unknown ACKs are ignored, and dangling reservations
are cleaned without clearing a newer command. This feature does not add durable
PostgreSQL command history.

## Position semantics

The backend requires both database status ONLINE and an unexpired, valid Redis
heartbeat before admission or MQTT dispatch. A starting position uses the robot's
cached position on its current group/map, otherwise its assigned docking polygon's
PostGIS centroid. No position key is created until successful execution.

Coordinates are local-map meters with a bottom-left origin: NORTH increases Y,
SOUTH decreases Y, EAST increases X, WEST decreases X. The validated target must
be within inclusive map dimensions. The starting coordinate and target are
snapshotted for execution, so cache expiration during the command does not change
the agreed movement. Changed robot group/map cancels pending work.

`robot:{uuid}:position` contains robot/group/map IDs, X/Y, command ID, and update
time. Its 43,200-second TTL starts or refreshes only on a successful update.
Disconnects, timeouts, failed actions, and duplicate ACKs neither change position
nor extend retention. Cleaning tasks plan around buffered no-go zones, obstacles,
other docks, and peer positions.

## Verification

Use the isolated runner; it disables protected environment/secret sources before
application imports:

```sh
.venv/bin/python scripts/test_rabbitmq.py tests/unit/test_robot_action.py tests/unit/test_robot_action_topic.py tests/unit/test_rabbitmq_queue.py tests/unit/test_bot_status_service.py
```

The standalone integration runner exercises the real Redis/RabbitMQ/MQTT
roundtrip with disposable test infrastructure and a fake database repository:

```sh
docker compose -f tests/integration/robot_actions/compose.yaml -p pleaco-robot-action-tests up -d --wait
.venv/bin/python scripts/test_robot_actions.py --integration tests/integration/test_robot_action_roundtrip.py tests/integration/test_cleaning_task_redis.py
docker compose -f tests/integration/robot_actions/compose.yaml -p pleaco-robot-action-tests down
```

The disposable services use localhost ports 5673 (RabbitMQ), 6380 (Redis), and
1884 (MQTT). The tests launch the sibling `pleaco-mock-device` with a fresh,
synthetic environment and temporary state files. They verify the actual
20-second delay and continuing heartbeats, failure retries, duplicate ACKs,
atomic position writes, disconnects, timeouts, restart recovery, and eviction.
See the runner and integration tests for the explicit opt-in configuration.
Never use deployment credentials or inspect protected environment files for tests.
