# Pleco Robot Actions — Migration from Per-Robot Queues to Shared Queues

- **Document type** — Technical migration plan and implementation runbook
- **Date** — 2026-11-08
- **Status** — Proposed
- **Scope** — The RabbitMQ command and ACK transport for `pleco.robot.actions`

> **Basis and limits.** This plan is based on the current robot-actions contract supplied for Pleco. No live backend repository or RabbitMQ configuration was inspected, so function names and example declarations are illustrative. Verify the existing `RobotActionTopic`, reusable queue abstraction, consumer handlers, deployment topology, and integration tests before changing production code. In this document, **"one consumer per queue" means one consumer per queue for a single active backend deployment**. A multi-process or multi-instance deployment requires an additional explicit strategy (see §5).

---

## 1. Executive summary

**Decision:** Keep the single durable RabbitMQ topic exchange `pleco.robot.actions`, but **replace one durable queue per robot with two fixed shared queues**:

1. `pleaco-backend.robot-actions.commands`, bound to `robot.*.command`.
2. `pleaco-backend.robot-actions.acks`, bound to `robot.*.ack`.

Initially run **one active consumer for each queue**, with `prefetch=1`. Do not hold a command delivery while waiting for the simulator's 20-second result: the command consumer processes **dispatch**, while the ACK consumer processes **execution results**.

**Outcome:** Adding, removing, or reconnecting robots does not require RabbitMQ queue declarations or consumer subscriptions. Robot identification remains in the routing key **and** message envelope, and Redis remains the authority for one outstanding command per robot.

### Intended non-goals

- No change to API paths, request/response shape, HTTP error semantics, RBAC, or command lifecycle states.
- No change to MQTT topics, QoS 1, no-retain behavior, simulator 20-second execution delay, or simulator deduplication.
- No new PostgreSQL command-history table, trajectory planning, obstacle avoidance, or frontend broadcasting.
- No change to the existing definition of a *positive* robot ACK: it means **execution succeeded**.
- No immediate change to transport publisher design, Redis state model, or position-calculation rules except necessary concurrency fixes.

---

## 2. Current agenda: what exists today and why it should change

### 2.1 Current message flow

```text
POST /api/v1/bots/{bot_id}/commands
    -> Router -> Handler -> Service -> Repository
    -> Redis: command intent + reservation
    -> RabbitMQ topic exchange: pleco.robot.actions
        routing key: robot.{uuid}.command
            -> durable per-robot queue:
               pleaco-backend.robot-actions.{uuid}
               binding: robot.{uuid}.*
               prefetch=1, single-active-consumer
            -> command handler -> MQTT publish
               pleco/robots/{uuid}/commands
            -> simulator waits ~20s, executes, returns ACK
               pleco/robots/{uuid}/acks
            -> long-lived MQTT ACK receiver
            -> RabbitMQ same topic exchange:
               routing key: robot.{uuid}.ack
            -> same per-robot queue / handler
            -> Redis transition + confirmed position update
```

The per-robot queue contains **both** `.command` and `.ack` deliveries. Its `single-active-consumer` setting serializes deliveries **within that robot's queue**.

### 2.2 Startup today

1. Authentication and HTTP routes can initialize independently of robot-action transport availability.
2. A tracked background setup task retrieves registered robots.
3. For every robot, the service declares/binds a durable queue and starts a subscription; missing subscriptions are retried with five-second delays and a bounded attempt count.
4. RabbitMQ transport failures do not prevent basic API startup.
5. Shutdown cancels/awaits initialization and reconciliation tasks, then shuts down MQTT and RabbitMQ.
6. Creating a robot can require declaring an additional queue; unknown ACKs must **not** create queues.

### 2.3 Existing guarantees that must survive

| Area | Contract to preserve |
|---|---|
| API | `POST /api/v1/bots/{bot_id}/commands` returns 202 with command envelope. Status and position GETs remain unchanged. |
| Authorization | Members, moderators, admins, owners can command robots in their active group; guests read only; other-group/unknown robot -> 404. |
| Admission | Only one pending command per robot; busy/offline/stale -> 409; map/origin/out-of-bounds -> 400; liveness verification failure -> 503. |
| MQTT | Commands `pleco/robots/{robot_id}/commands`, results `pleco/robots/{robot_id}/acks`; QoS 1; no retain. |
| Identity | Validate topic/payload robot identity, command ID, attempt, action, ownership/map, and deadline. |
| ACK meaning | Positive robot ACK confirms execution success. MQTT PUBACK and RabbitMQ publisher confirm **do not**. |
| Robot retry | Negative robot ACK permits three new attempts after attempt 1: attempts 1–4 total, each with liveness checks. |
| Transport retry | Delivery/handler failures retain the existing bounded five-second retry and terminal DLQ semantics; do not increment robot attempt for an AMQP transport retry. |
| Timing | Default `ROBOT_COMMAND_TIMEOUT_SECONDS=60`; bounds queued dispatch and each ACK wait. No ACK timeout triggers a robot-action retry. |
| Redis | Command intent, per-attempt publish markers, full-record compare-and-swap, atomic success/position/reservation release, and one-second reconciler. |
| Recovery | An uncertain publish may replay **the same attempt**; simulator deduplicates `(command_id, attempt)`. Confirmed sends awaiting ACK are not resent. |
| Position | Update `robot:{uuid}:position` only on valid successful ACK; TTL=43,200 seconds; failure/timeout/duplicate ACK never refreshes it. |
| Data retention | Redis command records expire after 12 hours; no durable PostgreSQL command-history added. |
| Safe cancellation | Offline/stale accepted events cancel pending commands; group/map changes cancel pending work; late/duplicate ACKs have no side effects. |

### 2.4 Current pain points

- Startup work and AMQP subscriptions grow roughly with registered-robot count.
- Every robot introduces durable broker metadata and (under the current setup) retry/DLQ resources.
- Deploying multiple backend processes multiplies consumer registrations and recovery work.
- New robots require transport provisioning, despite sharing the same message contract.
- Operators must inspect many queues even when most robots are idle.

**Clarification:** You **already have one shared topic exchange**. The migration targets per-robot **queues/bindings/consumers**, not the exchange itself.

---

## 3. New architecture

### 3.1 Main routing topology

```text
                           FastAPI HTTP command service
                                      |
                             Redis command intent
                                      |
                                      v
                  +--------------------------------------+
                  | pleco.robot.actions                  |
                  | durable RabbitMQ TOPIC exchange      |
                  +--------------------------------------+
                        |                      |
            robot.*.command             robot.*.ack
                        |                      ^
                        v                      |
          +-------------------------+  +-----------------------+
          | pleaco-backend.         |  | pleaco-backend.       |
          | robot-actions.commands  |  | robot-actions.acks    |
          | durable queue           |  | durable queue         |
          +-------------------------+  +-----------------------+
                        |                      |
                  1 consumer               1 consumer
                  prefetch=1               prefetch=1
                        |                      |
                 dispatch handler           ACK handler
                        |                      |
                 MQTT commands              Redis CAS
                        |                + position update
                     Robot                    ^
                        |                      |
                 MQTT execution ACK           |
                        |                      |
                 long-lived MQTT ACK receiver-+
                       (publishes robot.{uuid}.ack to exchange)
```

> The MQTT ACK receiver **publishes to the exchange**; it does not directly invoke the ACK queue handler. The arrow above is conceptual, not a second direct ACK path.

### 3.2 Proposed naming and bindings

| RabbitMQ resource | Name / value | Responsibility |
|---|---|---|
| Existing exchange | `pleco.robot.actions` | Durable, type `topic`; **retain**. |
| Command queue | `pleaco-backend.robot-actions.commands` | All robot command dispatch requests. |
| Command binding | `robot.*.command` | Every `robot.{uuid}.command` event. |
| ACK queue | `pleaco-backend.robot-actions.acks` | All robot execution acknowledgements. |
| ACK binding | `robot.*.ack` | Every `robot.{uuid}.ack` event. |
| Main queue durability | `durable=true`, `exclusive=false`, `auto_delete=false` | Survive broker/application restarts. |
| Consumer configuration | 1 active consumer per queue, `prefetch=1`, manual acknowledgement | Conservative first rollout. |
| Transport retry | Separate delayed retry queue **per event lane** (2 total) | Preserve five-second bounded retries. |
| Terminal failure | Separate DLQ **per event lane** (2 total) | Inspect irrecoverable command/ACK transport failures. |

`*` matches exactly one period-delimited routing-key segment. The UUID is one segment, e.g. `robot.14e845d7-a98b-4fea-bfee-56938b435b32.command`.

**Do not change existing routing key format or MQTT wire format** during this migration. Robot IDs are still extracted and validated against the envelope; wildcards are only a routing convenience and are **not** authorization.

### 3.3 Consumer and handler responsibilities

**Command consumer** (`robot.*.command`):

1. Decode event, require valid robot/command/attempt/action identity, compare routing robot ID with payload ID.
2. Load authoritative Redis command state; verify reservation, deadline, expected attempt, group/map ownership, and online/fresh status (as existing service does).
3. Ignore/ack stale, duplicate, already completed, or cancelled intents *without MQTT side effects*.
4. Dispatch via the existing deadline-bounded disposable MQTT QoS 1 publisher; respect its DNS/connect/PUBACK timeout and socket-close behavior.
5. Persist or reconcile the per-attempt publication marker, then settle the RabbitMQ delivery according to existing reliable-dispatch rules.
6. **Do not await the robot's execution ACK** within this consumer; the simulator may take 20 seconds.

**ACK consumer** (`robot.*.ack`):

1. Validate MQTT topic/payload identity before publication to RabbitMQ and revalidate in service processing.
2. Match the envelope to a pending Redis command and exact attempt; check deadline, ownership/map, action equivalence, and duplicate/late status.
3. If `ack=true`, atomically transition to `SUCCEEDED`, update confirmed position, and release the reservation.
4. If `ack=false`, apply the existing negative-ACK attempt 1–4 rules (with fresh online checks) or mark terminal `FAILED`.
5. Ignore safely any unknown/late/duplicate ACK; **never create queues** or new commands based on incoming ACKs.
6. Acknowledge the RabbitMQ delivery only once required durable/Redis effects have completed or the event is intentionally classified as harmless/stale.

**Important race:** A fast ACK might arrive before the dispatcher finishes storing its MQTT publication marker. New independent queues expose this concurrency more clearly than the old per-robot queue. Define and test a state-machine rule so that a valid ACK is not lost and a later publication-marker update cannot overwrite terminal success; use CAS and reconcile the publication result safely.

### 3.4 What does not change

```text
Router -> Handler -> Service -> Repository
              |
          Redis CAS / reservation / deadline checks
              |
        MQTT to the same robot topics
```

No database query or position calculation should be added to MQTT transport. Position determination remains in the service/repository boundary, including cached position and docking-polygon centroid fallback.

---

## 4. Retry and DLQ migration (explicitly design before switching)

The current per-robot queues declare their own delayed retry and DLX resources via the reusable queue abstraction. **Do not move to shared queues and accidentally lose bounded retries.**

### 4.1 Recommended fixed retry topology

Use dedicated *shared* retry resources per lane so command retries never land in the ACK queue and vice versa. Names below are proposals; adapt to existing naming patterns:

```text
Normal:
  pleco.robot.actions (topic)
      robot.*.command -> robot-actions.commands
      robot.*.ack     -> robot-actions.acks

On transient handler/transport failure:
  robot-actions.commands --DLX--> robot-actions.retry (topic)
      original key robot.{uuid}.command
          -> robot-actions.commands.retry (TTL=5000ms)
          --TTL expiry / DLX--> pleco.robot.actions
          -> robot-actions.commands

  robot-actions.acks --DLX--> robot-actions.retry (topic)
      original key robot.{uuid}.ack
          -> robot-actions.acks.retry (TTL=5000ms)
          --TTL expiry / DLX--> pleco.robot.actions
          -> robot-actions.acks

On retry exhaustion:
  publish with confirm to a suitable terminal DLX/DLQ lane;
  only settle the source delivery after successful handoff.
```

Suggested names:

| Resource | Proposed name |
|---|---|
| Retry exchange (topic) | `pleaco-backend.robot-actions.retry` |
| Command retry queue | `pleaco-backend.robot-actions.commands.retry` |
| ACK retry queue | `pleaco-backend.robot-actions.acks.retry` |
| Terminal DLX (topic) | `pleaco-backend.robot-actions.dlx` |
| Command DLQ | `pleaco-backend.robot-actions.commands.dlq` |
| ACK DLQ | `pleaco-backend.robot-actions.acks.dlq` |

**Routing detail:** If implementing the example TTL/DLX return loop, **do not override** `x-dead-letter-routing-key` on the source or retry queues. Retaining the original `robot.{uuid}.command`/`.ack` routing key allows the message to return through the correct wildcard binding. Bind the appropriate retry queue and terminal DLQ to the matching routing pattern. If your existing retry abstraction overrides routing keys, explicitly adapt it and test round-trips before using the example topology.

**Bounded retry detail:** A five-second TTL loop without a retry budget becomes infinite. Preserve existing transport-delivery retry counts and final DLQ routing. Validate how `x-death` counts, application retry headers, and the reusable queue abstraction interact. Do not confuse a **transport redelivery of attempt 1** with a **negative robot ACK that creates attempt 2**. Retrying transport errors must keep `(command_id, attempt)` unchanged.

**Operational detail:** Hardcoded DLX queue arguments are consistent with the stated current contract, but RabbitMQ generally recommends policies for easier live changes. Keep the existing explicit-arguments strategy for a minimal migration; consider policies separately, not as an untested cutover change.

### 4.2 Retry failure handling

- If terminal-DLQ publication fails, do not silently acknowledge and drop an important event. Record a clear error, preserve/retry the source delivery, and rely on idempotency.
- If the retry queue or DLX is misconfigured, raise an initialization health error; fail robot-action processing closed while allowing unrelated HTTP endpoints to initialize.
- Apply the 60-second **command/attempt deadline** at every dispatch/re-dispatch, including delayed transport redeliveries: a retry arriving after expiry must not move the robot.
- The ACK transport path must not create an application-level robot retry on **missing ACK/timeout**. Only a *negative robot execution ACK* triggers the configured attempts 1–4.
- Protect against queue growth and poison messages; monitor retry/DLQ depth, age, and oldest deadline.

---

## 5. Exactly one consumer per queue: deployment model

### 5.1 First rollout: one backend process

One FastAPI process may host two independent RabbitMQ consumers:

```text
FastAPI process
  +-- consumer A: shared command queue, prefetch=1
  +-- consumer B: shared ACK queue,     prefetch=1
```

A consumer is a **RabbitMQ subscription with a callback handler**, not an entire FastAPI instance.

### 5.2 If more than one FastAPI worker/instance is already running

**Do not accidentally start a new consumer in every Uvicorn/Gunicorn worker** if the agreed limit is one active consumer globally. A lifespan/startup hook runs per process; three application processes each registering two subscriptions means six registered consumers.

Choose **one** of these and record it in deployment configuration:

- **Recommended for preserving one *active* consumer across multiple backend instances:** declare the two new shared queues with `x-single-active-consumer=true`. Multiple instances may register standby consumers, but RabbitMQ allows only one *active* consumer per queue and promotes another when needed. This preserves failover but not higher throughput. `prefetch=1` does not independently guarantee that an async callback never spawns concurrent background tasks; enforce handler concurrency too.
- **Alternative:** move RabbitMQ consumers into one dedicated worker process/service, and have API processes act as publishers only. This provides exactly one registered subscription for each queue but requires its own process supervision and high-availability plan.

**Initial plan:** Use **one active consumer per shared queue**, retain Single Active Consumer on the **new shared queues if multi-instance startup may register additional consumers**, and do not add parallel consumers during this migration. Unlike earlier performance-oriented suggestions, removing SAC is **not** needed for the agreed single-active-consumer rollout. Do not change the SAC queue argument later by simply redeclaring the same durable queue; changing immutable declaration arguments typically requires a separate queue migration.

### 5.3 Performance tradeoff

With two queues and one active consumer each, the system has at most one outstanding RabbitMQ delivery per queue under `prefetch=1`. All robots share the command dispatch lane. This is acceptable only if **dispatch ends promptly**; if DNS/connect/PUBACK routinely consumes most of the 60-second deadline, a command backlog can delay unrelated robots. Set queue latency alerts. A future design can add consumers or fixed partitions **after** proving per-robot Redis concurrency correctness.

---

## 6. Detailed implementation steps

Each step includes required code changes and a verification gate. Avoid changing HTTP/MQTT protocol and queue topology in the same unrelated refactor.

### Phase A — Inventory and baseline

**Step A1 — Locate current code paths.**

- Find `RobotActionTopic`, the reusable queue abstraction, dynamic queue naming, queue declarations, `.bind()`, `.consume()`, SAC/prefetch options, retry/DLX creation, message handlers, and publisher confirmations.
- Locate robot-registration queue setup and the startup task that queries robots; identify how missing subscription retries and shutdown work.
- Identify the MQTT ACK receiver and its RabbitMQ `.ack` publisher.
- Identify Redis reservation, full-record CAS, publication markers, timeout/reconciler, group/map cancellation, and position update code.
- Record whether any handlers parse robot identity from the **queue name** rather than the message routing key/envelope.
- Inspect active process count (Uvicorn workers, Gunicorn workers, containers, replicas) and current consumer count.

**Step A2 — Snapshot existing RabbitMQ topology and readiness.**

- Export broker definitions or equivalent topology metadata using the operator-approved method (names, bindings, durable flags, consumer tags, `x-arguments`, retry TTL, DLX, queue types).
- Record ready/unacknowledged messages in **all** per-robot main, retry, and dead-letter queues; do not forget retry messages that are waiting in TTL queues.
- Record producer publish routes, health metrics, message age, 202 latency, MQTT publication latency, ACK latency, and command timeouts.
- Verify the exact RabbitMQ version and queue type in use; do not silently change classic/quorum type in this topology migration.

**Gate A:** A complete inventory and baseline exists; existing tests are green before any code changes.

### Phase B — Define shared topology in code

**Step B1 — Add named shared queue configuration.**

- Add constants for the two main queues and binding keys.
- Keep `pleco.robot.actions` and `robot.{uuid}.command` / `robot.{uuid}.ack` unchanged.
- Add fixed retry and DLQ resources per lane (Phase B2).
- Choose `x-single-active-consumer` intentionally based on §5; use `prefetch=1` and manual acknowledgements.
- Use durable, non-exclusive, non-auto-delete queues.
- Ensure declarations are **idempotent** and match broker-side arguments; a queue-property mismatch is a startup failure, not an instruction to delete an existing queue.

Illustrative configuration (not repository API):

```python
ROBOT_ACTION_EXCHANGE = "pleco.robot.actions"

ROBOT_COMMAND_QUEUE = "pleaco-backend.robot-actions.commands"
ROBOT_ACK_QUEUE = "pleaco-backend.robot-actions.acks"

ROBOT_COMMAND_BINDING = "robot.*.command"
ROBOT_ACK_BINDING = "robot.*.ack"

ROBOT_ACTION_PREFETCH = 1
# Set True if multiple processes may subscribe but only one should be active.
ROBOT_ACTION_SINGLE_ACTIVE_CONSUMER = True
```

**Step B2 — Provision delayed retries and terminal DLQs.**

- Replace *per-robot* retry queue/DLX creation with *fixed per-lane* resources.
- Preserve the existing bounded retry budget and five-second delay.
- Check the original routing key survives a full retry return trip, including UUID identity validation.
- Verify command failures do not end up in the ACK retry lane and vice versa.
- Verify failed DLQ publications do not cause silent message loss.

**Gate B:** On a clean disposable broker, topology initialization creates exactly two main queues, two retry queues, and two terminal DLQs (assuming the recommended one-per-lane topology), regardless of robot count. The existing exchange is reused.

### Phase C — Decouple startup from robot inventory

**Step C1 — Replace startup robot enumeration.**

Old concept:

```python
for robot in await robot_repository.list_registered_robots():
    await robot_action_topic.ensure_robot_queue(robot.id)
    await robot_action_topic.subscribe_robot(robot.id)
```

New concept:

```python
async def setup_robot_action_consumers() -> None:
    # Illustrative calls; adapt to the existing topic/queue abstraction.
    await robot_action_topic.ensure_shared_topology()
    await robot_action_topic.consume_commands(handle_robot_command)
    await robot_action_topic.consume_acks(handle_robot_ack)
```

- Remove the startup dependency on `robot_repository.list_registered_robots()` for RabbitMQ topology.
- Eliminate `ensure_robot_queue(robot_id)` from robot registration, command admission, and ACK processing.
- Keep validation against existing robot/group/map data in **service** methods where required; "no database query at startup" does **not** mean "skip ownership validation".
- Keep resilient initialization as a **tracked, awaited-on-shutdown background task**, so RabbitMQ/MQTT downtime does not break unrelated authentication/HTTP routes.
- Preserve five-second bounded setup retry semantics. As topology is now fixed, retries should repair **missing shared resources/consumers**, not enumerate robot IDs.
- Ensure `queue.consume(...)` is registered only once per queue per process; don't duplicate consumer registrations across retries.

**Gate C:** Startup performs no query listing robots for queue creation; robot registration makes no RabbitMQ queue; setup retry does not duplicate subscriptions.

### Phase D — Split command vs ACK handling

**Step D1 — Route existing message handlers to the correct queue.**

- Command queue handles only `.command` deliveries.
- ACK queue handles only `.ack` deliveries.
- Prefer preserving the existing service commands/ACK methods rather than introducing duplicate business logic.
- Validate `routing_key` suffix and robot UUID against the payload, even after a retry.
- Handle invalid messages with the existing bounded transport retry/terminal-DLQ policy; avoid treating untrusted payloads as a request to create RabbitMQ resources.

**Step D2 — Make dispatch non-blocking with respect to execution time.**

- Dispatch may await the **bounded MQTT connect/PUBACK publication** and its Redis state transitions.
- Dispatch must **not** await the simulator's 20-second execution result.
- If you currently hold the RabbitMQ command delivery until a robot ACK, separate that wait from dispatch before cutting over.
- Keep the existing forced-close logic: publisher socket is closed before disconnect; cleanup cannot flush buffered movement commands after a deadline.

**Step D3 — Prove concurrent cross-queue state safety.**

Test all of:

- Valid robot ACK arrives while command publication marker is being persisted.
- Redis CAS rejects a stale marker write after a terminal ACK.
- Duplicate command delivery for the same `(command_id, attempt)` does not cause a new movement execution.
- Duplicate/late ACK does not update position, extend TTL, free a newer reservation, or schedule another attempt.
- ACK for the wrong robot, group, map, command, attempt, or action has no effect.
- Negative ACK creates the next logical attempt only once, up to the same four-attempt limit.
- Unconfirmed MQTT publication is reconciled by the existing one-second mechanism; a confirmed send awaiting ACK is not resent.
- If Redis fails, admission/dispatch/ACK transitions fail closed.

**Gate D:** Two queues can process different robots without unsafe overlap for the *same* robot, and command completion is not overwritten by a late dispatch update.

### Phase E — Preserve lifecycle and shutdown guarantees

**Step E1 — Maintain readiness separation.**

- Basic FastAPI/HTTP availability should not depend on RabbitMQ/MQTT initialization succeeding.
- Robot command submission must still reject appropriately when required transport or liveness checks cannot be performed; no optimistic 202 for an unrecorded/ineligible command.
- Distinguish basic app health from *robot-actions readiness* so an outage is visible to operators.

**Step E2 — Shutdown order.**

1. Stop accepting new command dispatch work where appropriate (deployment/drain control).
2. Cancel/await shared consumer initialization and stop new deliveries.
3. Let safe in-flight handlers finish within graceful timeout; otherwise let RabbitMQ redeliver unacknowledged messages.
4. Cancel/await Redis reconciliation tasks.
5. Stop MQTT components/publishers safely, including disposable publisher worker termination.
6. Close RabbitMQ channels and connections.

Use the established application shutdown model; never acknowledge an unfinished delivery merely to force shutdown.

**Gate E:** Repeated start/stop/reconnect does not create extra consumers; intentional crashes recover without executing a fresh logical robot attempt.

### Phase F — Test in disposable infrastructure

Use the existing protected environment isolation; do **not** inspect production credentials or import protected environment/secret files into tests.

Run the existing isolated unit suite:

```sh
.venv/bin/python scripts/test_rabbitmq.py \
  tests/unit/test_robot_action.py \
  tests/unit/test_robot_action_topic.py \
  tests/unit/test_rabbitmq_queue.py \
  tests/unit/test_bot_status_service.py
```

Run the actual disposable integration services:

```sh
docker compose \
  -f tests/integration/robot_actions/compose.yaml \
  -p pleaco-robot-action-tests up -d --wait

.venv/bin/python scripts/test_robot_actions.py \
  --integration tests/integration/test_robot_action_roundtrip.py

docker compose \
  -f tests/integration/robot_actions/compose.yaml \
  -p pleaco-robot-action-tests down
```

Expected local ports: RabbitMQ `5673`, Redis `6380`, MQTT `1884`. Tests must use the existing synthetic device environment and temporary state files.

**Add/update topology tests** that assert:

- Exactly two main shared queues regardless of whether the fake repository has 0, 1, 100, or 1,000 robots.
- Main bindings are **exactly** `robot.*.command` and `robot.*.ack`.
- Adding a robot doesn't change the queue count or create a subscription.
- Multiple command UUIDs reach the command handler and multiple ACK UUIDs reach the ACK handler.
- One active consumer exists per queue under the tested deployment configuration.
- Unknown ACK cannot create a queue.
- Five-second retry paths preserve routing identity, retry budget, and terminal DLQ outcome.
- Broker restart, MQTT publication failures, Redis failures, reconnect, duplicate ACK, and backend restart keep their existing behaviors.

**Retain existing end-to-end tests** for: the real 20-second simulator ACK delay, heartbeats during work, four negative-ACK attempts, deadlines, position TTL, disconnect/timeouts, eviction, and stale/out-of-order deliveries.

**Concurrency test** (new, mandatory): orchestrate a command handler and ACK handler for the same robot such that ACK wins the race; assert only one terminal state and one position write.

**Gate F:** Existing and new suites pass without requiring live deployment secrets or real robot hardware.

---

## 7. Safe deployment / cutover plan

**Critical RabbitMQ behavior:** A topic exchange copies a matching publication to **every bound queue**. If both a legacy queue (`robot.{uuid}.*`) and a shared queue (`robot.*.command` or `.ack`) are bound simultaneously, **both receive the same event**. Adding the new bindings while old traffic is live can therefore double-dispatch commands or double-process ACKs unless every path is rigorously idempotent. Do **not** use an uncontrolled rolling rollout of old and new consumers.

### 7.1 Preferred cutover: brief controlled command pause

**Preconditions:** Current deployment topology and backlog are known; staging integration suite is green; operations have an approved pause window. Read-only APIs and unrelated application functions may remain available if the code supports it.

1. **Prepare release and backup.** Record old queue/binding/retry/DLQ definitions. Save a rollback build and exact deployment configuration.
2. **Block new command submissions** temporarily (deployment feature flag, admission gate, or controlled maintenance mode). Keep returning an explicit failure rather than silently accepting commands with no dispatch path.
3. **Let current robot commands settle**: wait for pending 20-second simulator executions and ACK processing, subject to the existing deadline. Do not alter or extend deadlines to clear the queue.
4. **Drain/inspect all legacy main and retry queues**. A queue with zero ready messages but one unacknowledged delivery is *not* drained. Retry queues may contain delayed messages that are not yet visible in a main queue. Record all outstanding command IDs/attempts in Redis and queue depths.
5. **Handle lingering work deliberately**: let it finish, reconcile expired items to their existing terminal state, or use an approved recovery plan. Do not purge queues as a shortcut. Keep terminal DLQs for investigation.
6. **Stop legacy consumers** and prevent old application processes from re-registering per-robot queues or bindings.
7. **Remove/unbind old live routing paths** only after confirming their relevant queues are drained and there is no accepted command dependent on those paths. Keep recoverable definitions/evidence for rollback. **Do not delete nonempty queues.**
8. **Deploy the new topology and shared consumers.** Prefer starting the new main queues **after** legacy live bindings are disabled, so commands cannot be duplicated into both topologies. Set up fixed retry/DLQ paths.
9. **Verify one active consumer per shared queue** (and no active legacy command consumers), correct topic bindings, retry TTL, and healthy MQTT/Redis/RabbitMQ readiness.
10. **Run smoke tests** with one robot and then two robots: command published once, 20-second result, position changed only on successful ACK, second concurrent command for same robot rejected.
11. **Resume command submissions** and monitor all queue depths, age, consumer activity, Redis state transitions, MQTT publication latency, 409/503 rates, and DLQs.
12. **Remove obsolete per-robot queues later**, only after a monitoring period, backlog verification (including delayed retries), retention/evidence review, and explicit cleanup approval.

**Important:** Simply stopping old consumers does not stop old **durable bindings** from receiving copied messages. Unbind legacy routing paths during the cutover or accept that they will accumulate copies. Conversely, do not unbind a queue that still contains unique work needed for recovery.

### 7.2 Why a live dual-topology rollout is not the default

Running both consumer architectures against the same exchange is **fan-out**, not load balancing. Redis CAS and simulator deduplication reduce damage but do not make duplicate publication harmless in every transport crash window. A safe zero-downtime migration would require an explicitly engineered and tested fencing mechanism or alternate routing version that ensures only one topology can dispatch each logical attempt. That is outside this migration's initial scope.

### 7.3 Rollback (if smoke checks fail)

1. Pause new command submissions immediately.
2. Stop shared consumers and wait for / recover in-flight RabbitMQ deliveries; inspect new shared **main and retry queues** before changing bindings.
3. Reconcile accepted command IDs/attempts in Redis. Never blindly republish a *new* attempt for an uncertain MQTT send.
4. Restore the recorded legacy per-robot bindings and consumers using the rollback build, **only after** preventing shared queues from receiving duplicate active traffic.
5. Handle outstanding new-topology messages one by one (drain, migrate with verified identity, or allow existing deadlines to expire via documented reconciliation). Do not purge to force a clean dashboard.
6. Run the baseline smoke suite, restore submissions, and retain new DLQs/logs for incident review.

**Irreversibility warning:** A command already delivered over MQTT **cannot be retracted** by RabbitMQ rollback. The device currently does not have an independent execution-expiry wire contract; preserve deadline/liveness checks before any replay and maintain simulator deduplication.

---

## 8. Verification checklist / acceptance criteria

- [ ] The only RabbitMQ **main** queues for robot actions are `pleaco-backend.robot-actions.commands` and `pleaco-backend.robot-actions.acks`.
- [ ] Both are durable, correctly bound, and created independently of database robot enumeration.
- [ ] Exactly one **active** consumer per main queue; `prefetch=1`; no consumer remains attached to old per-robot action queues.
- [ ] New robot registration causes **zero** new broker queues, bindings, or consumers.
- [ ] `.command` and `.ack` routing works for arbitrary existing UUIDs, including a robot registered after startup.
- [ ] MQTT topics, QoS 1, no-retain flag, simulator delay, and `(command_id, attempt)` deduplication remain unchanged.
- [ ] A RabbitMQ publisher confirm or MQTT PUBACK is never treated as execution success.
- [ ] Existing HTTP codes, RBAC, command lifecycle, deadlines, and retention remain unchanged.
- [ ] Only one pending command is allowed per robot; different robots can have pending commands concurrently.
- [ ] Command consumer never holds a delivery for the simulator's 20-second execution wait.
- [ ] ACK-before-publication-marker race is safe; Redis terminal transition cannot be overwritten.
- [ ] Transport retry stays five seconds and bounded; transport retry does not increment the application attempt.
- [ ] Negative robot ACK triggers at most three additional attempts; ACK timeout triggers none.
- [ ] Duplicate/unknown/late/wrong-identity ACKs cannot change position or release another command's reservation.
- [ ] Redis state and `robot:{uuid}:position` CAS/TTL behavior remains unchanged.
- [ ] Reconciler behaves correctly after restart, publication uncertainty, Redis eviction, and connectivity changes.
- [ ] Terminal DLQs are inspectable and never hide an infinite retry loop.
- [ ] Failed transport startup does not block unrelated HTTP/auth startup; robot-actions health reports degraded state.
- [ ] A broker restart or backend restart does not create extra consumer registrations.
- [ ] Rollback procedure has been exercised in disposable integration infrastructure.

---

## 9. Operational monitoring and guardrails

Minimum suggested metrics/alerts, measured separately for **commands** and **acks**:

| Signal | Why it matters |
|---|---|
| Main queue `messages_ready`, `messages_unacknowledged` | Detect dispatch/ACK backlog or stuck handlers. |
| Consumer count and active-consumer flag | Detect zero consumers, duplicates, or unexpected SAC failover. |
| Old per-robot queue population | Ensure decommissioning did not leave active bindings/consumers. |
| Oldest message age / time until command deadline | A global queue can let one slow publisher delay another robot. |
| MQTT publication duration and failures | A single command consumer can become a bottleneck. |
| ACK processing latency | Protect 60-second ACK deadline. |
| Retry and DLQ depth by lane | Detect transport errors and poison messages. |
| Commands in `QUEUED`, `AWAITING_ACK`, terminal states | Detect reconciliation gaps. |
| Duplicate/stale/invalid ACK counts | Surface identity and race issues without applying side effects. |
| Redis CAS rejection and reconciler recovery metrics | Detect concurrency conflicts or crash recovery problems. |

Use a small load test with multiple robots to prove queue dwell time stays comfortably below the existing deadline. If one consumer becomes saturated, **do not immediately raise concurrency** without testing Redis serializability and publication-marker races. Investigate slow network operations, then consider more consumers or a fixed number of hash partitions as a separate architecture change.

---

## 10. Implementation task checklist (suggested PR sequence)

| PR | Change | Review focus |
|---|---|---|
| **PR 1** | Constants, shared topology abstraction, two fixed main queues plus retry/DLQ support; isolated tests | Broker metadata and key preservation; no behavior switch yet. |
| **PR 2** | Shared command/ACK consumer handlers; service reuse; race-safe Redis tests | No 20-second dispatch hold; terminal state safety. |
| **PR 3** | Remove robot-list startup provisioning and robot-registration queue creation behind cutover configuration | Idempotent setup/shutdown; no hidden DB inventory query. |
| **PR 4** | Expand unit/integration/load/restart tests | Multi-robot messages, bounded retry, ACK timing, DLQ, rollback. |
| **Deploy** | Controlled traffic pause, drain old paths, switch bindings/consumers, smoke-test, resume | No simultaneous active old/new delivery paths. |
| **Cleanup** | Remove obsolete queues/resources after verification | No pending, unacked, delayed, or forensic messages lost. |

---

## 11. Open questions to verify against repository/deployment

These are **checks**, not blockers to writing the architecture. Confirm them before executing the plan:

1. Does production run **one** FastAPI process or multiple Gunicorn/Uvicorn workers/containers? The answer determines whether SAC is necessary to enforce one active consumer per queue.
2. Does the current per-robot action consumer **wait for the execution ACK**, or does it settle dispatch immediately after MQTT publication recording? If it waits, splitting is a required behavioral change.
3. Does the reusable queue abstraction assume the **queue name contains the robot UUID**? If so, move to routing key + validated envelope extraction.
4. How exactly is the existing **transport retry budget** tracked (headers, `x-death`, application state)? Reuse its semantics while changing queue destinations.
5. What happens if ACK arrives **before** MQTT-publish marker commit? Define and test allowed CAS transitions explicitly.
6. Is the single-active-consumer flag currently set on classic or quorum queues? Keep broker version/queue-type compatible.
7. Do any services publish directly to a **named per-robot queue** instead of the exchange? Those publishers must be migrated before old queues are removed.
8. What operational gate pauses new commands without interfering with 20-second in-flight ACKs? Document an approved deployment procedure.

---

## 12. References (external RabbitMQ behavior)

The current Pleco contract in §§2–3 comes from the supplied implementation description; the following are external RabbitMQ documentation references for routing and operations:

- RabbitMQ Exchanges: https://www.rabbitmq.com/docs/exchanges — topic bindings, `*` matching, multi-queue fan-out.
- RabbitMQ Consumers: https://www.rabbitmq.com/docs/consumers — consumer subscriptions and Single Active Consumer.
- RabbitMQ Consumer Prefetch: https://www.rabbitmq.com/docs/consumer-prefetch — meaning of `prefetch=1`.
- RabbitMQ Dead Letter Exchanges: https://www.rabbitmq.com/docs/dlx — DLX/TTL retry paths and routing-key handling.
- RabbitMQ Queues: https://www.rabbitmq.com/docs/queues — durable queue properties and ordering caveats.

**Final architectural principle:** **One exchange routes all robot actions; two shared queues separate dispatch from results; Redis enforces per-robot state; MQTT carries the same robot wire contract.** Scale consumers only after validating the one-consumer-per-queue migration.
