# 🏗️ Microservices Mastery — From Monolith to Production

> *"You don't start with microservices. You earn the right to use them."*
> — An SDE-3 who learned the hard way.

---

## 📖 The Story

You just joined **ShopKart** — a fast-growing e-commerce startup. The entire backend is a single Node.js monolith. 50K lines. One `server.js` to rule them all. It works... until it doesn't.

This series follows your journey from **"everything is on fire"** to **"we have 12 services running in Docker, talking through Kafka, and I can deploy any one of them without breaking the others."**

Every chapter is a problem you face. Every solution is what you'd actually build at work.

---

## 🗺️ Chapter Map

<table>
<tr><th>#</th><th>Chapter</th><th>You'll Learn</th><th>Status</th></tr>
<tr style="background:#ef444430"><td>01</td><td><strong>[[01-The-Monolith-That-Broke]]</strong></td><td>Why monoliths fail at scale. The pain points that force you to split.</td><td>📖</td></tr>
<tr style="background:#f59e0b30"><td>02</td><td><strong>[[02-When-To-Break-When-To-Stay]]</strong></td><td>Decision framework. Conway's Law. The "too early" trap.</td><td>📖</td></tr>
<tr style="background:#22c55e20"><td>03</td><td><strong>[[03-Your-First-Microservice]]</strong></td><td>Extract User Service from the monolith. Node.js + Express. First split.</td><td>📖</td></tr>
<tr style="background:#3b82f620"><td>04</td><td><strong>[[04-Docker-Containerization]]</strong></td><td>Docker from zero. Dockerfile, images, containers, docker-compose.</td><td>📖</td></tr>
<tr style="background:#8b5cf620"><td>05</td><td><strong>[[05-Service-Communication]]</strong></td><td>REST vs gRPC vs async messaging. When to use what.</td><td>📖</td></tr>
<tr style="background:#22c55e20"><td>06</td><td><strong>[[06-API-Gateway-Pattern]]</strong></td><td>Kong, Express Gateway. Single entry point. Auth, rate limiting.</td><td>📖</td></tr>
<tr style="background:#f59e0b30"><td>07</td><td><strong>[[07-Database-Per-Service]]</strong></td><td>Multiple DBs. Data consistency. Saga pattern. CQRS.</td><td>📖</td></tr>
<tr style="background:#ef444430"><td>08</td><td><strong>[[08-Message-Queues-RabbitMQ]]</strong></td><td>RabbitMQ from zero. Queues, exchanges, dead letters. Real code.</td><td>📖</td></tr>
<tr style="background:#3b82f620"><td>09</td><td><strong>[[09-Event-Streaming-Kafka]]</strong></td><td>Kafka from zero. Topics, partitions, consumer groups. Real code.</td><td>📖</td></tr>
<tr style="background:#8b5cf620"><td>10</td><td><strong>[[10-Resilience-Patterns]]</strong></td><td>Circuit breaker, retry, bulkhead, timeout. Don't let one death kill all.</td><td>📖</td></tr>
<tr style="background:#22c55e20"><td>11</td><td><strong>[[11-Observability-Stack]]</strong></td><td>Logging, tracing, monitoring. Find the needle in 12 service haystacks.</td><td>📖</td></tr>
</table>

---

## 📂 Deep Dives (Progressive Learning Paths)

Each topic starts from CSE fundamentals and builds to SDE-3 production level.

### 🐳 Docker (5 files)

| # | File | Level | What's Inside |
|---|------|:---:|---------------|
| 00 | [[deep-dives/docker/00-What-Is-Docker]] | Beginner | Containers vs VMs, building blocks, namespaces/cgroups, first container |
| 01 | [[deep-dives/docker/01-Dockerfile-Mastery]] | Intermediate | Every Dockerfile instruction, layer caching, multi-stage builds |
| 02 | [[deep-dives/docker/02-Docker-CLI-And-Workflows]] | Intermediate | All CLI commands, volumes, networking, daily workflow |
| 03 | [[deep-dives/docker/03-Docker-Compose-From-Zero]] | Intermediate | YAML, services, every compose feature, dev setup with hot reload |
| 04 | [[deep-dives/docker/04-Production-Multi-Service]] | Advanced | Running 6 services + Redis + Postgres + RabbitMQ with one command |

### 📨 Kafka (5 files)

| # | File | Level | What's Inside |
|---|------|:---:|---------------|
| 00 | [[deep-dives/kafka/00-Event-Driven-Architecture]] | Beginner | Sync vs async, events/brokers, Queue vs Pub/Sub vs Stream, EDA patterns |
| 01 | [[deep-dives/kafka/01-Kafka-Core-Concepts]] | Beginner | Brokers, topics, partitions, offsets, consumer groups, replication |
| 02 | [[deep-dives/kafka/02-Setup-And-First-Message]] | Intermediate | Docker KRaft setup, CLI tools, first Node.js producer/consumer |
| 03 | [[deep-dives/kafka/03-KafkaJS-Deep-Dive]] | Advanced | Producer/consumer config, DLQ, retry, admin client, graceful shutdown |
| 04 | [[deep-dives/kafka/04-Production-Patterns]] | Advanced | Full production pipeline, partitioning strategies, exactly-once |

### 🐰 RabbitMQ (5 files)

| # | File | Level | What's Inside |
|---|------|:---:|---------------|
| 00 | [[deep-dives/rabbitmq/00-Message-Queues-101]] | Beginner | Post office analogy, what/why queues, first hello world |
| 01 | [[deep-dives/rabbitmq/01-Core-Concepts]] | Beginner | Exchanges, bindings, routing, virtual hosts, message journey |
| 02 | [[deep-dives/rabbitmq/02-Exchange-Types-Masterclass]] | Intermediate | Direct, Fanout, Topic exchanges + work queues with code |
| 03 | [[deep-dives/rabbitmq/03-Reliability-And-Delivery]] | Advanced | Ack/nack, persistence, DLQ, TTL, poison messages, pub confirms |
| 04 | [[deep-dives/rabbitmq/04-Production-Pipeline]] | Advanced | Full ShopKart pipeline with all reliability patterns |

### ⚡ gRPC (4 files)

| # | File | Level | What's Inside |
|---|------|:---:|---------------|
| 00 | [[deep-dives/grpc/00-API-Communication-Fundamentals]] | Beginner | REST deep dive, HTTP/1.1 vs HTTP/2, JSON vs binary, API styles |
| 01 | [[deep-dives/grpc/01-Protocol-Buffers]] | Intermediate | .proto syntax, all types, enums, maps, oneof, schema evolution |
| 02 | [[deep-dives/grpc/02-gRPC-Core-Concepts]] | Intermediate | 4 RPC types, channels, metadata, deadlines, error codes, interceptors |
| 03 | [[deep-dives/grpc/03-Building-gRPC-Services]] | Advanced | Full ShopKart gRPC services, load balancing, TLS |

### 🔐 Auth (4 files)

| # | File | Level | What's Inside |
|---|------|:---:|---------------|
| 00 | [[deep-dives/auth/00-Authentication-Fundamentals]] | Beginner | AuthN vs AuthZ, bcrypt, sessions, cookies, XSS/CSRF, CORS |
| 01 | [[deep-dives/auth/01-JWT-Complete-Guide]] | Intermediate | JWT structure, HS256 vs RS256, access/refresh tokens, revocation |
| 02 | [[deep-dives/auth/02-OAuth2-And-SSO]] | Intermediate | OAuth2 flows, PKCE, OpenID Connect, Google/GitHub login |
| 03 | [[deep-dives/auth/03-Auth-In-Distributed-Systems]] | Advanced | Token propagation, API gateway auth, service mesh, mTLS |

### 🔄 Distributed Transactions (3 files)

| # | File | Level | What's Inside |
|---|------|:---:|---------------|
| 00 | [[deep-dives/distributed-transactions/00-ACID-And-Distributed-Problems]] | Beginner | ACID, isolation levels, 2PC, CAP theorem, BASE, outbox pattern |
| 01 | [[deep-dives/distributed-transactions/01-Consistency-Models]] | Intermediate | Consistency spectrum, CRDTs, idempotency, distributed locks, ordering |
| 02 | [[deep-dives/distributed-transactions/02-Saga-Pattern-Implementation]] | Advanced | Choreography vs orchestration sagas with full ShopKart code |

---

## 🎯 Progress Tracker

### Core Chapters
- [ ] Ch 01 — The Monolith That Broke
- [ ] Ch 02 — When To Break, When To Stay
- [ ] Ch 03 — Your First Microservice (Node.js)
- [ ] Ch 04 — Docker Containerization
- [ ] Ch 05 — Service Communication
- [ ] Ch 06 — API Gateway Pattern
- [ ] Ch 07 — Database Per Service
- [ ] Ch 08 — RabbitMQ
- [ ] Ch 09 — Kafka
- [ ] Ch 10 — Resilience Patterns
- [ ] Ch 11 — Observability

### Deep Dives (26 files across 6 topics)
- [ ] 🐳 Docker (00-04) — Containers → Compose → Production
- [ ] 📨 Kafka (00-04) — EDA → Core Concepts → KafkaJS → Production
- [ ] 🐰 RabbitMQ (00-04) — Queues → Exchanges → Reliability → Production
- [ ] ⚡ gRPC (00-03) — REST/HTTP/2 → Protobuf → Core → Services
- [ ] 🔐 Auth (00-03) — Fundamentals → JWT → OAuth2 → Distributed
- [ ] 🔄 Distributed Transactions (00-02) — ACID/CAP → Consistency → Sagas

### Milestones
- [ ] 🏁 Can explain monolith vs microservices trade-offs
- [ ] 🏁 Can containerize a Node.js service with Docker
- [ ] 🏁 Can set up inter-service communication (REST + events)
- [ ] 🏁 Can implement saga pattern for distributed transactions
- [ ] 🏁 Can set up RabbitMQ + Kafka from scratch
- [ ] 🏁 Can design a resilient microservice system end-to-end

---

## 🧰 Tech Stack Used Throughout

<table>
<tr><th>Tool</th><th>Purpose</th></tr>
<tr style="background:#22c55e20"><td><strong>Node.js + Express</strong></td><td>All microservices</td></tr>
<tr style="background:#3b82f620"><td><strong>Docker + Docker Compose</strong></td><td>Containerization & orchestration</td></tr>
<tr style="background:#f59e0b30"><td><strong>PostgreSQL</strong></td><td>Relational data (users, orders)</td></tr>
<tr style="background:#8b5cf620"><td><strong>MongoDB</strong></td><td>Product catalog, flexible schema</td></tr>
<tr style="background:#ef444430"><td><strong>Redis</strong></td><td>Caching, session store, pub/sub</td></tr>
<tr style="background:#22c55e20"><td><strong>RabbitMQ</strong></td><td>Task queues, reliable messaging</td></tr>
<tr style="background:#3b82f620"><td><strong>Apache Kafka</strong></td><td>Event streaming, real-time sync</td></tr>
<tr style="background:#f59e0b30"><td><strong>Kong / Express Gateway</strong></td><td>API Gateway</td></tr>
<tr style="background:#8b5cf620"><td><strong>Prometheus + Grafana</strong></td><td>Monitoring & dashboards</td></tr>
</table>

---

> [!success] 🎬 Start Here
> Go to **[[01-The-Monolith-That-Broke]]** — the story begins with a 3 AM production incident.
