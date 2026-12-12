# Relay: distributed real-time chat

Relay is a chat backend split into microservices. It uses Java 21, Spring Boot 3.5, Spring Cloud Gateway, Eureka, Kafka, Redis and one PostgreSQL database per service. Two `chat-service` instances run side by side, and users connected to different instances can message each other in real time through a single gateway.

I built it to learn how a message moves through a distributed system: ordering, deduplication, fan-out across instances, failure handling and observability. It runs locally with Docker Compose and has not been deployed to a cloud environment. The [known limitations](#known-limitations) and the [load-test results](#load-testing) include the points where it breaks down.

![Relay demo](docs/demo.png)

## What it does

- Register and log in with JWT access tokens (15 min) and rotating refresh tokens (14 days). Reusing a revoked refresh token revokes the whole token family.
- Create 1:1 and group conversations (up to 256 members) and add or remove members.
- Send text messages over STOMP/WebSocket (up to 4096 bytes). Messages are delivered in per-conversation order with a server-assigned sequence number.
- Typing indicators, delivered/read receipts and online/offline presence.
- Fetch history with cursor pagination, and sync missed messages after a reconnect by asking for everything after a given sequence number.
- Per-user rate limiting at the gateway and on the send path.
- Metrics, dashboards and distributed tracing (Prometheus, Grafana, Zipkin).

The frontend is a small vanilla JS client with no build step. It exists to demonstrate the backend, not as a polished UI.

## Architecture

```mermaid
flowchart LR
  B[Browser<br/>STOMP client] -->|REST + WebSocket| GW[Gateway<br/>JWT, rate limit, circuit breakers]
  GW --> AUTH[auth-service]
  GW --> CHAT["chat-service ×2"]
  GW --> HIST[history-service]
  GW --> PRES[presence-service]

  CHAT -->|chat.message.command| K[(Kafka)]
  K --> HIST
  HIST -->|outbox → chat.message.persisted| K
  K -->|every instance consumes| CHAT
  CHAT -->|push to local sessions| B

  CHAT -->|connect / heartbeat| K
  K --> PRES
  PRES --- R[(Redis)]
  GW --- R
  CHAT --- R

  AUTH --- DA[(authdb)]
  CHAT --- DC[(chatdb)]
  HIST --- DH[(historydb)]
```

A more detailed diagram (topics, consumers, observability) is in [`docs/architecture-diagram.md`](docs/architecture-diagram.md).

### Services and data ownership

| Service | Responsibility | Owned data |
|---|---|---|
| **gateway** | Single entry point: JWT validation, per-user rate limiting, CORS, circuit breakers, load balancing, aggregated Swagger UI | none (uses Redis for rate limits) |
| **auth-service** | Register, login, refresh, logout; BCrypt password hashing; HS256 JWTs | `authdb`: users, refresh tokens |
| **chat-service** (×2) | WebSocket/STOMP endpoint, conversations and members, send path, fan-out to local sessions, typing and receipts | `chatdb`: conversations, members, outbox |
| **history-service** | System of record for messages: dedup, per-conversation sequence numbers, history queries, read watermarks | `historydb`: messages (hash-partitioned), conversation state, membership projection, read state, outbox |
| **presence-service** | Online/offline state with a Redis TTL | Redis |
| **discovery-server** | Eureka service registry | none |

Services do not share tables. They communicate through Kafka. The one synchronous service-to-service call is chat-service asking auth-service whether a user exists when someone is invited; it is wrapped in a timeout, retry and circuit breaker.

### Life of a message

1. The client sends a message to `/app/chat.send` with a client-generated UUID.
2. chat-service checks that the sender is a member, applies a Redis token-bucket rate limit, and publishes a command to Kafka. The key is the conversation id, so all messages for one conversation land on one partition. The client gets a `sent` ack once Kafka accepts the record. At that point the message is not yet stored in history.
3. history-service consumes the command. In one transaction it checks whether the message id was already seen, assigns the next sequence number for the conversation (`UPDATE ... RETURNING`), stores the message and writes an outbox row.
4. An outbox poller publishes the `persisted` event to Kafka.
5. Every chat-service instance consumes `persisted` in its own consumer group. Each instance pushes the message to the conversation members that have a WebSocket session on that instance, then emits a `DELIVERED` receipt.

Messages are therefore only shown as delivered after they have been stored with a real sequence number. The cost is one extra broker hop.

## Quick start

Requires Docker with Compose. The first run builds seven images with Maven, so it takes a few minutes. The stack is about 17 containers; my load tests ran on an 8-CPU, 6.5 GiB machine.

```bash
docker compose up -d --build
```

| Component | URL |
|---|---|
| Frontend demo | http://localhost:18088 |
| Gateway (API + WebSocket) | http://localhost:18080 |
| Swagger UI (all services) | http://localhost:18080/swagger-ui.html |
| Eureka | http://localhost:18761 |
| Grafana (admin / admin) | http://localhost:13000 |
| Prometheus | http://localhost:19090 |
| Zipkin | http://localhost:19411 |
| PostgreSQL | localhost:15432 (auth), 15433 (chat), 15434 (history) |
| Redis / Kafka | localhost:16379 / localhost:19092 |

### Try it with two tabs

1. Open http://localhost:18088 in two browser tabs.
2. Register `alice` in one and `bob` in the other.
3. In Alice's tab, paste Bob's user UUID (shown in his sidebar) and click **+ 1:1**.
4. Send messages both ways. The gateway spreads WebSocket connections across the two chat-service instances, and the header shows which instance serves each tab.

## API

Everything goes through the gateway and needs `Authorization: Bearer <access token>` unless noted. OpenAPI docs are generated per service and aggregated at `/swagger-ui.html`.

| Method | Path | Purpose |
|---|---|---|
| POST | `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` | Auth (public) |
| GET | `/users/me` | Current user |
| POST | `/conversations/direct`, `/conversations/group` | Create a conversation |
| POST / DELETE | `/conversations/{id}/members[/{userId}]` | Add or remove members |
| GET | `/conversations` | List my conversations |
| GET | `/history/conversations/{id}/messages?afterSeq&limit` | Cursor pagination and reconnect sync (limit capped at 200) |
| GET | `/history/conversations/{id}/state` | Delivered and read watermarks |
| GET | `/presence/{userId}`, `/presence?ids=` | Presence |
| WS | `/ws?access_token=<jwt>` | STOMP. Send to `/app/chat.send`, `/app/chat.typing`, `/app/chat.receipt`; subscribe to `/user/queue/*` |

## Design decisions

Longer write-ups are in [`docs/adr/`](docs/adr/) and [`docs/architectural-decisions.md`](docs/architectural-decisions.md).

- **Kafka instead of Redis Pub/Sub.** Partitioning by conversation id gives per-conversation ordering, and the log allows replay and dead-letter topics. Redis is used only for ephemeral data (presence and rate limits).
- **Persist before fan-out.** A message is delivered only after history has assigned its sequence number, so clients can order messages and detect gaps.
- **One consumer group per chat instance.** Every instance sees every `persisted` event and delivers only to its own local sessions. This avoids sticky routing, so any instance can serve any user. The cost is that every instance processes every message (see limitations).
- **Idempotent writes.** The client generates the message id, and history skips ids it has already stored. The check-then-insert logic is safe because only one consumer per partition writes a given conversation.
- **Transactional outbox.** history-service and chat-service write events to an outbox table in the same transaction as the data, and a poller publishes them using `FOR UPDATE SKIP LOCKED`, so several pollers could run safely.
- **Watermark receipts.** Delivery and read state is stored as one `last_delivered_seq` and `last_read_seq` per user per conversation, not one row per message, so group chats do not multiply writes.
- **Read model for history.** history-service keeps its own projection of conversation membership (built from Kafka events), so history queries need no call to chat-service.
- **Failure handling.** Kafka consumers retry with exponential backoff and then publish to a `.DLT` topic. The chat-to-auth call has a retry and a circuit breaker. If Redis is unavailable, the chat send path allows the message (it fails open).

## Observability

- A provisioned Grafana dashboard ("Relay: Distributed Chat Overview") shows active WebSocket connections per instance, message throughput, end-to-end delivery latency, Kafka consumer lag, rate-limit rejections, outbox backlog and JVM heap/CPU.
- Prometheus discovers and scrapes every service replica through Docker service discovery.
- Zipkin collects traces (Micrometer Tracing, 100% sampling).

## Testing

```bash
./mvnw verify
```

There are 9 test classes with 29 test methods:

- Unit tests for token handling, the auth service, the WebSocket auth interceptor, conversation logic, the gateway's WebSocket token filter and send-path metrics.
- Integration tests for the auth flow and the history ingest path, which use Testcontainers PostgreSQL and therefore need Docker running.
- A dead-letter test that uses an in-JVM `@EmbeddedKafka` broker.

There is no automated end-to-end test of the full path through the gateway, Kafka and two chat instances. That path is covered only by the manual demo and the k6 load test. There is also no CI workflow in the repo yet, and no frontend tests.

## Load testing

[`loadtest/relay-load.js`](loadtest/relay-load.js) drives STOMP over WebSocket through the gateway with k6. Each virtual user registers once, opens a 1:1 conversation with a shared peer and sends a message every 2 seconds; the test measures the time from send to echo.

```bash
K6_PROMETHEUS_RW_SERVER_URL=http://localhost:19090/api/v1/write \
K6_PROMETHEUS_RW_TREND_STATS="avg,med,p(95),p(99),max" \
  k6 run --out experimental-prometheus-rw loadtest/relay-load.js
```

**At 150 virtual users** (two runs, about 37 to 39 messages per second): delivery latency p95 was 229 to 286 ms and p99 was 243 to 354 ms, with no WebSocket or HTTP errors.

**Where it breaks.** A stress run up to 600 virtual users ([`loadtest/relay-stress.js`](loadtest/relay-stress.js)) failed its 2-second latency threshold, with p95 around 11.7 s. Kafka consumer lag stayed at 0. The history outbox poller (batch of 50 every 200 ms, about 250 events per second) could not keep up with about 300 messages per second offered, and its backlog grew to about 3,000 rows. Latency started degrading at roughly 500 virtual users. This limit is configurable (larger batches, shorter delay or more poller instances), but I have not re-tested with those changes.

Everything ran on one shared machine that also hosted Kafka, the databases and the load generator, so these numbers show relative behaviour and not a production ceiling. Details are in [`loadtest/RESULTS.md`](loadtest/RESULTS.md).

## Known limitations

- **Local-only setup.** One Kafka broker (replication factor 1), one Postgres per service and one gateway. Credentials in `docker-compose.yml` are development defaults (`relay`/`relay`, Grafana `admin`/`admin`, and a shared HS256 JWT secret), and Prometheus mounts the Docker socket for service discovery. None of this is suitable for a public deployment as-is.
- **Token in the WebSocket URL.** Browsers cannot set an `Authorization` header on a WebSocket upgrade, so the client passes `?access_token=`, which can end up in access logs. Tokens expire after 15 minutes, but a short-lived ticket exchange would be better.
- **Fan-out cost grows with instance count.** Every chat instance consumes every persisted message and looks up the conversation's members in its database before checking for local sessions.
- **Outbox throughput ceiling.** See the load-test section: about 250 events per second per poller at the default settings.
- **`sent` does not mean stored.** The sender's `sent` ack means Kafka accepted the command. Durability is confirmed only when the `persisted` event comes back.
- **Eventually consistent membership.** history-service builds its membership view from events, so a removed member may still be able to read history for a short time after removal.
- **Dead-letter handling is manual.** Failed records go to partition 0 of the `.DLT` topic and there is no replay tool.
- **Limited allowed origins.** CORS and WebSocket origins are restricted to `localhost`, so the frontend would need configuration changes before running anywhere else.
- **Scope.** Text messages only, no attachments, no message search and no end-to-end encryption.

## Possible next steps

Increase outbox throughput and re-run the stress test; add a CI workflow and an end-to-end test of the cross-instance path; move to RS256 with a JWKS endpoint; run Kafka with replication factor 3 and Postgres read replicas; deploy to Kubernetes or a managed cloud environment; store media in object storage.

## Project layout

```
chat-events/        shared event records (no business logic)
discovery-server/   Eureka
gateway/            Spring Cloud Gateway (reactive)
auth-service/       users, JWT access and refresh tokens
chat-service/       WebSocket relay, conversations, fan-out
history-service/    message store, history queries, receipts
presence-service/   online/offline state
frontend/           vanilla HTML/JS demo client (no build step)
ops/                database init SQL, Kafka topic script, Prometheus, Grafana, Nginx
loadtest/           k6 scripts and results
docs/               architecture, decision records, diagrams
```

Built with Maven as a multi-module project (`pom.xml` at the root). The `docs/adr/` records are written phase by phase and include the measurements taken at each step.
