# Module 6: Kafka integration

Project: Agentic QA Platform
Files this module is about:
- [`app/src/kafka/kafka-producer.service.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/app/src/kafka/kafka-producer.service.ts)
- [`app/src/orders/orders.service.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/app/src/orders/orders.service.ts)
- [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml) (the `kafka` service)
- [`agent-service/src/descriptor/components/kafka.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/descriptor/components/kafka.ts)
- [`tests/support/kafka.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/kafka.ts)

---

## 1. What problem this solves, now

OrderFlow tells the outside world: an order's status just changed. That's what the `orders.status-changed` Kafka topic is for. But orders can't depend on Kafka. If Kafka goes down, creating and updating orders still has to work. Orders are created and updated in Postgres, not in Kafka. Kafka only announces what already happened in Postgres.

The rest of this module walks through the code that makes that true. Then it tests, for real, what actually happens when Kafka goes down — not in theory.

## 2. The producer, in full

The entire integration lives in one small file, `KafkaProducerService`. Its own doc comment states the design intent bluntly:

> *Best-effort event publish. Must never throw or block the caller's business transaction — if Kafka is unavailable, the app keeps working exactly as it did before this producer existed.*

Two things make that true in code, not just in a comment:

**Connecting never crashes app startup — but it can delay it.** `onModuleInit()` tries to connect once, and if that fails, it just logs a warning and moves on — `connected` stays `false`. NestJS waits for every module's `onModuleInit()` to finish before it starts accepting any HTTP requests at all, and this one only "finishes" once the connection attempt has either succeeded or given up. Verified live, twice, with Kafka stopped before the app container itself restarted: the app didn't accept a single request — not `/customers`, not anything — until roughly 6-7 seconds in, exactly when the Kafka warning finally logged. So Kafka being down never crashes the app or keeps it down permanently, but it does genuinely delay when the *entire* app becomes reachable, not just the Kafka-touching parts of it.

**Publishing never throws.** `publish()` checks `connected` first — if it's `false`, the call returns immediately, no network attempt at all. If it *is* connected, the actual `producer.send()` call is wrapped in a `try`/`catch` that only ever logs a warning on failure. No error ever propagates back to whatever called `publish()`.

## 3. Order matters: the database write happens first

Look at `orders.service.ts`'s `create()` and `updateStatus()`: in both, the Postgres write — creating the order, or updating its status and history in one `$transaction` — happens *before* `kafkaProducer.publish()` is ever called.

This ordering is a real design choice, not an accident. If it were reversed — publish first, then write to the database — a Kafka message could go out describing an order that doesn't actually exist yet. And if the database write then failed for an unrelated reason, downstream consumers would have already reacted to an event that never really happened. Writing to Postgres first avoids that: the order's actual state is always correct and durable on its own, and the Kafka message is just a *notification* of something that has already, definitely happened — not a promise of something that might not.

## 4. What "best-effort" really costs — tested live, not assumed

The file's own comment says publish "must never throw or block the caller's business transaction." That's true. But it doesn't say publishing is *fast* when Kafka is unreachable — and that's worth checking for real rather than assuming.

**The experiment:** stop the real `kafka` container, then create a real order through the live API.

```
docker stop agentic-qa-platform-kafka-1
curl -X POST http://localhost:3000/orders -d '{"customerId":1,"items":[{"productId":1,"quantity":1}]}'
```

**The result:** the order was created successfully — HTTP 201, a real row in Postgres — exactly as the design promises. But the request took **14.5 seconds** to come back, not the near-instant response it normally is.

The app's own logs explain why. `KafkaProducerService`'s Kafka client is configured with `retry: { retries: 3 }` — kafkajs's own connection-retry policy, separate from the code's `try`/`catch`. With the broker actually down, the real log shows repeated `[Connection] Connection timeout` and `getaddrinfo ENOTFOUND kafka` errors, with kafkajs backing off and retrying its own connection attempt — `retryCount: 0` → `1` → `2` → `3`, `retryTime` growing each time (307ms, then 702ms, then 1564ms...) — and this whole cascade runs *twice* before kafkajs finally gives up and `producer.send()`'s promise rejects. Only then does the code's own warning fire: `Failed to publish to orders.status-changed: Connection timeout`. The request returns successfully immediately after that.

**The honest lesson:** "best-effort" here means *the request can never fail because of Kafka* — not *the request is unaffected by Kafka being down*. A caller waiting on this endpoint pays real wall-clock time for kafkajs's own retry policy to exhaust itself, every single time, for as long as the broker stays unreachable. The order will always be saved — that's the one thing best-effort actually promises. Speed isn't part of that promise.

## 5. Recovery is automatic — also confirmed live, not assumed

After restarting the `kafka` container and waiting for its healthcheck to pass, the very next order-status update returned in **61 milliseconds** — completely normal speed — and the app's logs showed nothing at all: no warning, no error. No restart of the `app` container was needed, and nothing in the code has any explicit "try reconnecting" logic.

That's because `connected` was never set back to `false` after the outage — it's only ever set `false` if the *initial* `onModuleInit()` connection attempt fails, which didn't happen here (the app had already connected successfully at startup, before this test). Once the broker came back, kafkajs's own producer transparently reconnected the next time `producer.send()` was called. The application itself never noticed the outage at all — kafkajs handled the reconnect entirely on its own.

## 6. Two other places touch Kafka — briefly, since they're covered elsewhere

This module is about the app's own producer. Two other parts of the system also talk to Kafka, but for different reasons, already covered in earlier modules:

- **The Discovery Agent explores Kafka through a real, separate MCP server** — `ghcr.io/tuannvm/kafka-mcp-server`, a third-party Go binary, launched as its own sibling Docker container (`docker run --network=host`) rather than an in-process tool. It only reads — lists topics, samples messages, checks consumer group lag — never publishes. See `agent-service/src/descriptor/components/kafka.ts` and Modules 1–2.
- **The test suite has its own verification consumer** (`tests/support/kafka.ts`), used to assert a real message actually got published during a scenario — with a fresh, timestamped consumer group id on every run so one run's leftover messages can never be mistaken for another's. See Module 4.

Neither of those is what makes the app resilient to Kafka being down — that's entirely `KafkaProducerService`, covered above.

## 7. Key files at a glance

| File | Role |
|---|---|
| [`app/src/kafka/kafka-producer.service.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/app/src/kafka/kafka-producer.service.ts) | The entire best-effort publish mechanism — connect-without-crashing (though it can delay startup), publish-without-throwing |
| [`app/src/orders/orders.service.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/app/src/orders/orders.service.ts) | Calls `publish()` only after the Postgres write already succeeded — the ordering that keeps Kafka a pure side effect |
| [`docker-compose.yml`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/docker-compose.yml) | The `kafka` service — single-node KRaft broker (no ZooKeeper), dual listeners for in-network vs. host access |
| [`agent-service/src/descriptor/components/kafka.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/agent-service/src/descriptor/components/kafka.ts) | Wires the Discovery Agent to a real third-party Kafka MCP server, run as its own Docker container |
| [`tests/support/kafka.ts`](https://github.com/alexandrkotov/agentic-qa-platform/blob/main/tests/support/kafka.ts) | The test suite's own read-only verification consumer (Module 4) |

---

*Next module: CI — GitHub Actions, and what's actually verified on a real runner.*