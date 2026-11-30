# Proposed robot heartbeat timeout reconciliation

**Status: design proposal.** The behavior below is not implemented yet. For the
current MQTT, RabbitMQ, Redis, PostgreSQL, and Socket.IO path, see
[Robot Status: Mock Device to Frontend](ROBOT_STATUS_REALTIME_DATA_FLOW.md).

## Problem

If the backend is down when the broker publishes a robot's `robot.offline` Last
Will, the backend can miss that event. PostgreSQL then still says `ONLINE` after
restart. Today, the Redis heartbeat key expires after 60 seconds, but nothing
turns that expiry into a database status change. The bot list reads
`connection_status` from PostgreSQL, so it can show an offline robot as online
with `last_seen_at: null`.

The proposal uses missed heartbeats as evidence of **unknown connectivity**:
`STALE`. An explicit `robot.offline` event still means `OFFLINE`. A `STALE`
robot should appear disconnected in the UI, while retaining the distinction
from a confirmed disconnect in the API and Socket.IO payload.

## Proposed state rules

| Trigger | Current state | New state | PostgreSQL and frontend effect |
| --- | --- | --- | --- |
| Accepted `robot.online` | `OFFLINE` or `STALE` | `ONLINE` | Persist the transition and publish `robot.status`. |
| Valid heartbeat | `ONLINE` | `ONLINE` | Refresh Redis receive time only; no database write or Socket.IO event. |
| No recent heartbeat after the timeout | `ONLINE` | `STALE` | Persist the transition and last known heartbeat time, then publish `robot.status`. |
| Valid heartbeat | `STALE` | `ONLINE` | Refresh Redis, persist recovery, then publish `robot.status`. |
| Accepted `robot.offline` or LWT | `ONLINE` or `STALE` | `OFFLINE` | Persist the confirmed transition and publish `robot.status`. |
| Heartbeat without a newer `robot.online` event | `OFFLINE` | `OFFLINE` | Ignore it, as today; an explicit disconnect is not reversed by a heartbeat. |

`STALE` already exists in `RobotConnectionStatus`, but the current heartbeat
service accepts only `ONLINE` robots. The timeout and recovery paths require
service, cache, bot-list, and realtime changes. Robot identity and topic/payload
validation remain at MQTT ingestion; heartbeat processing remains direct and
does not pass through RabbitMQ.

## Flowchart

```mermaid
flowchart TD
    Start[Backend starts and MQTT subscribes] --> Grace[Allow a short startup heartbeat grace period]
    Grace --> Sweep[Run reconciler; repeat every 10 seconds]
    Sweep --> Healthy{MQTT and Redis healthy?}
    Healthy -- No --> Skip[Skip this pass and log failure]
    Skip --> Sweep
    Healthy -- Yes --> Candidates[Page through robots marked ONLINE in PostgreSQL]
    Candidates --> Lock[Lock one robot row and read its Redis receive time again]
    Lock --> Recent{Heartbeat age at most 60 seconds?}
    Recent -- Yes --> Keep[Keep ONLINE]
    Recent -- No --> Stale[Persist STALE and last known timestamp]
    Stale --> EmitStale[Publish robot.status to group and assigned map]
    Keep --> Sweep
    EmitStale --> Sweep

    Heartbeat[Validated MQTT heartbeat] --> RobotState{Persisted connection state?}
    RobotState -- ONLINE --> Refresh[Refresh Redis receive time]
    RobotState -- STALE --> Recover[Lock row; persist ONLINE and refresh Redis]
    Recover --> EmitOnline[Publish robot.status to group and assigned map]
    RobotState -- OFFLINE --> Ignore[Ignore until newer robot.online event]
    Offline[Accepted robot.offline or LWT] --> Confirm[Persist OFFLINE and publish robot.status]
```

The loop and heartbeat handler use the same robot row lock. The reconciler
checks Redis **after acquiring the lock**, so a heartbeat that won the lock
first keeps the robot online. If the timeout wins first, the next valid
heartbeat recovers `STALE → ONLINE`.

## Timing and timestamp storage

- Keep the existing 60-second freshness threshold initially. With the assumed
  10-second device heartbeat interval, this allows several missed messages.
  Measure real delay and jitter before changing it.
- Run the reconciler about every 10 seconds. After MQTT has subscribed on
  startup, wait about 20–30 seconds before treating a missing key as stale, so
  still-connected devices have time to send a heartbeat.
- Keep one Redis `robot:{robot_id}:last_seen_at` value containing the backend
  receive timestamp, but retain it longer than the freshness window (for
  example, 24 hours). Determine liveness by comparing its timestamp with the
  60-second threshold; do not rely on the key expiring exactly at that moment.
  This also lets the reconciler persist the last heartbeat time when it changes
  a robot to `STALE`.
- If the timestamp is missing, preserve the PostgreSQL `last_seen_at` value.
  A missing Redis key is not evidence of a precise last heartbeat time. A
  periodic PostgreSQL checkpoint would be needed to bound timestamp loss when
  Redis loses or evicts the key.

Redis key expiry notifications are unsuitable as the only trigger: they are
delivered through [fire-and-forget Pub/Sub](https://redis.io/docs/latest/manual/keyspace-notifications/)
and may be delayed. The current `allkeys-lru` policy can also
[evict a key before its TTL](https://redis.io/docs/latest/develop/reference/eviction/).
The reconciler must skip a pass when Redis cannot be read, rather than treating
an infrastructure failure as evidence that every robot is stale.

## Persistence, ordering, and delivery

Use the existing repository layer for database reads and writes. Select
`ONLINE` candidates in bounded pages, then lock and recheck each robot before
changing it. A deployment with multiple backend instances must still produce
one transition and one broadcast; the row lock and a status recheck make the
operation idempotent.

A timeout and heartbeat recovery are backend-generated transitions. They must
**not** advance `last_sequence_number` or replace `last_message_id`, because
those fields order device events. The current Redis status-cache script fences
updates only by device sequence, so it cannot safely project a transition from
`ONLINE` to `STALE` and back at the same sequence. Give the projected status a
separate monotonic backend revision, or an equivalent durable fence. Reject
older cache writes and Socket.IO publications after a newer revision commits.
This likely requires a database migration for a revision field; decide that
before implementation.

Publish `robot.status` only after a committed connectivity transition. Reuse
the existing payload and target the robot's persisted `group_id` and assigned
`map_id`. An unchanged heartbeat still has no Socket.IO event. The bot list
should return persisted `STALE` and its saved `last_seen_at`; for `ONLINE`, it
should use Redis only if the stored timestamp is within the freshness window.
Frontend clients should reload the bot list after reconnect because Socket.IO
does not replay a missed transition.

## Implementation checklist

1. Add configurable freshness threshold, startup grace, sweep interval, and
   longer timestamp retention. Keep them distinct.
2. Update Redis freshness reads and bot-list projection to compare timestamp
   age, including invalid or missing values.
3. Add a cancellable startup and periodic reconciler, with bounded database
   reads, Redis health checks, row-locked rechecks, and graceful shutdown.
4. Add `STALE → ONLINE` handling for validated heartbeats, while preserving the
   explicit `OFFLINE` rule and device sequence ordering.
5. Extend cache fencing and realtime publication for backend-generated
   transitions. Persist `last_seen_at` when a robot becomes `STALE`.
6. Cover startup after a missed LWT, a still-connected device during startup,
   Redis failure or eviction, concurrent heartbeat and sweep, repeated sweeps,
   delayed device events, and one `robot.status` event per actual transition.

Until this proposal is implemented, decreasing
`HEARTBEAT_REDIS_TTL_SECONDS` alone will only make the Redis key disappear
sooner; PostgreSQL will still report `ONLINE`.
