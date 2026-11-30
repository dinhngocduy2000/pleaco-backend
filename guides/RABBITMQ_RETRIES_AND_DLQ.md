# RabbitMQ retries and dead-letter queues

Each message carries its own `x-retry-count`. A missing header means zero.
The default `RABBITMQ_MAX_RETRIES=3` allows four handler attempts. Subscriptions
can override `max_retries`; `max_retries=0` or `requeue_on_error=False` disables retries.
Invalid JSON, invalid retry counts, and exhausted failures are rejected without requeue.

For each source queue `Q`, the application declares durable `Q.retry`, `Q.dlx`
(fanout), and `Q.dlq` resources before starting the consumer. It retains the source
queue's existing declaration arguments and durability setting.

```mermaid
flowchart LR
    Q[Source queue] --> H[Handler]
    H -->|Success| A[ACK]
    H -->|Failure below retry limit| R[Publish to Q.retry with count + 1]
    R -->|Broker confirms| A
    R -->|5 second message TTL expires| Q
    H -->|Exhausted or retries disabled| D[Reject without requeue]
    D --> X[Q.dlx]
    X --> DLQ[Q.dlq]
```

Retry publishing uses the default exchange with routing key `Q.retry`, so other
queues subscribed to the original topic do not receive retry copies. The header
`x-original-routing-key` preserves the topic routing key exposed to handlers.
Both `x-retry-count` and `x-original-routing-key` are reserved transport headers.
Bodies and message properties, including message/correlation IDs, are copied.
`CC` and `BCC` are removed to prevent additional routes. Backend publishes start
with count zero. An external message without an ID receives one on its first retry;
ambiguous redelivery of that original cannot share a guaranteed stable ID.

`RABBITMQ_PUBLISH_TIMEOUT=10` bounds publication waits. Confirmed publication is
required before ACK. Failed, returned, or uncertain publishes retain the original
through NACK/requeue or closed-channel recovery, without changing its retry count.
These transport failures do not consume the handler retry budget. Cancellation
also leaves delivery recovery to RabbitMQ. ACK failure after confirmed publication
can cause duplicates: handlers must tolerate at-least-once delivery.

## Install policies before enabling consumers

`rabbitmq/policies.json` contains six exact-match policies for the three existing
source queues. Source policies set `dead-letter-exchange=Q.dlx`. Retry policies set
`message-ttl=5000`, `dead-letter-exchange=""`, and `dead-letter-routing-key=Q`.
The default exchange routes expired messages back to the original queue. DLQs have
no expiry, dead-letter route, or consumer configured by this feature.

Policies apply to existing queues without deletion. They are imported explicitly,
not automatically on broker startup. **Starting consumers without these policies
can discard rejected messages or leave retries stuck indefinitely.** AMQP queue
declaration does not verify broker policy installation.

From the backend repository, first stop consumers and start/recreate only the
RabbitMQ service with the updated read-only policy-file mount. Preserve its data
volume. For a fresh stack, start RabbitMQ before starting the API.

```sh
docker compose stop api
docker compose up -d rabbitmq
docker compose exec -T rabbitmq rabbitmqctl await_startup
docker compose exec -T rabbitmq rabbitmqctl import_definitions /etc/rabbitmq/pleaco-policies.json
docker compose exec -T rabbitmq rabbitmqctl list_policies -p /
docker compose up -d api
```

Verify all six definitions before starting the API. The file targets vhost `/`;
adapt its `vhost` fields for other deployments. For a hosted broker, have its
administrator apply the same definitions through the management API or CLI before
deploying the consumers. No management credentials are needed by the application.

Existing policies must be reviewed before import: RabbitMQ selects the highest
priority matching policy rather than merging ordinary policies. Merge existing
required settings into these definitions and choose priorities that avoid ties.
Queue arguments or operator policies can override policy values. After startup,
verify the effective source DLX and retry TTL/return route in the management UI.
Do not delete/recreate source queues or reset the data volume.

To add a subscription, add its exact-match source and retry policies before
enabling it. Change the delay by updating the retry policy's `message-ttl` and
reimporting; changing retry limits uses application configuration or the subscription
override. Source queues retain their current types. Classic-queue dead-letter
transfers can lose messages during broker/target failures; durable queues and
publisher confirms do not turn those transfers into guaranteed at-least-once
dead-lettering. Quorum migration is a separate operational change.

## Inspect and recover

Monitor source unacknowledged messages, retry queue depth, DLQ depth, and
`RabbitMQ retry publish failed` logs. Alert on nonzero DLQ depth and sustained
retry backlog. Logs include queue, message ID, retry count, and exception type;
they omit payloads and exception text. DLQ payloads can contain email addresses
or OTPs, so inspect them only through authorized broker access.

Fix the underlying failure before replay. Replay is manual and should be bounded.
Malformed messages require correction before replay. This example uses an
already-authorized aio-pika connection and preserves the original message ID:

```python
from copy import copy
from uuid import uuid4

async def replay(connection, queue_name: str, limit: int = 10):
    channel = await connection.channel(publisher_confirms=True, on_return_raises=True)
    try:
        await channel.get_queue(queue_name, ensure=True)
        dlq = await channel.get_queue(queue_name + ".dlq", ensure=True)
        for _ in range(limit):
            original = await dlq.get(fail=False)
            if original is None:
                break
            outgoing = copy(original)
            outgoing.headers = {
                key: value for key, value in original.headers.items()
                if key not in ("CC", "BCC")
            }
            outgoing.headers["x-retry-count"] = 0
            outgoing.headers.setdefault("x-original-routing-key", original.routing_key)
            outgoing.message_id = original.message_id or str(uuid4())
            await channel.default_exchange.publish(
                outgoing, routing_key=queue_name, mandatory=True, timeout=10,
            )
            await original.ack()
    finally:
        # Unacknowledged DLQ deliveries are recovered if publication failed.
        await channel.close()
```

Broker-managed `x-death` records remain diagnostic history; retry limits use only
`x-retry-count`. Replaying can repeat side effects such as sending an email.

## Verification

The dedicated runner supplies synthetic settings and disables environment,
dotenv, and file-secret configuration sources before importing application code:

```sh
.venv/bin/python scripts/test_rabbitmq.py
```

Real-broker tests require a disposable management-enabled RabbitMQ instance.
They create unique resources, apply test policies, and delete only those resources.
They verify the five-second delay, four attempts, healthy-message progress,
subscriber isolation, malformed-message routing, policy updates on a queue with
backlog, and recovery across a client disconnect.

```sh
docker run -d --name pleaco-rabbitmq-dlq-test -p 5673:5672 -p 15673:15672 rabbitmq:4-management-alpine
docker exec pleaco-rabbitmq-dlq-test rabbitmqctl await_startup
.venv/bin/python scripts/test_rabbitmq.py tests/integration/rabbitmq --rabbitmq-test-url=amqp://guest:guest@localhost:5673/ --rabbitmq-test-management-url=http://localhost:15673
```

For a broker restart smoke check on this disposable instance, stop consumers after
a persistent retry is queued, restart the same container without removing its data,
then reconnect the consumer. Verify the message returns with its original ID,
incremented retry count, and original topic routing key. Also verify a message
already in the DLQ survives the restart. This restart check is manual; it is not
part of the automated client-disconnect test.

References: [RabbitMQ dead-letter exchanges](https://www.rabbitmq.com/docs/dlx),
[message TTL](https://www.rabbitmq.com/docs/ttl),
[aio-pika publisher behavior](https://docs.aio-pika.com/apidoc.html).
