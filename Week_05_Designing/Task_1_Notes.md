# Task 1: Architectural Exploration and Technical Dialogue Notes

**Project:** E-Farmers (Local Agricultural Marketplace & On-Demand Delivery Platform)  
**System Specification:** `project/AI4SE_Labs_2026/Week_05_Designing/Tasks/data/EFarmers.txt` (36 User Stories)  
**Session Roles:**
- **Lead Software Architect (Interviewer / Evaluator):** Primary Agent (representing student Dmitry Cherkes)
- **Senior Systems Architect & Coding Assistant (Interviewee):** Subagent (`arch_assistant`)
- **Primary Focus:** Deep comparative evaluation of 3 distinct architectures, low-level concurrency control, distributed consistency models, and non-functional failure trade-offs.

---

## 1. Domain Requirements & Architectural Drivers

From the 36 user stories in `EFarmers.txt`, six foundational architectural drivers were identified:

1. **Multi-Role User Lifecycle & Upgrades (US 1–3, 6, 12, 24, 29, 30):**
   - Users authenticate via Email or OAuth. Customers can dynamically upgrade to `Farmer` (publish insertions, manage inventory) or `Rider` (deliver orders). The system must handle composite and evolving roles without schema fragmentation.
2. **Catalog, Seasonal Calendar & Perishable Inventory (US 4, 7–11, 31):**
   - High read-to-write catalog with seasonal calendar forecasting. Highly perishable "expiring boxes" require strict stock reservation and zero overselling.
3. **Dual Buying Workflows (US 14–18, 21, 22, 32, 33):**
   - *Instant Checkout:* Add available boxes to cart $\rightarrow$ lock stock $\rightarrow$ payment gateway settlement.
   - *Seasonal Booking:* Pre-order unharvested goods from calendar $\rightarrow$ Farmer accepts/declines $\rightarrow$ deferred payment settlement upon acceptance.
4. **Subscription Fan-out & Notification Center (US 19, 20, 35, 36):**
   - Customers subscribe to specific farmers. Publishing an insertion triggers asynchronous fan-out alerts to thousands of subscribers.
5. **On-Demand Rider Logistics & Geo-Dispatch (US 25–27, 34):**
   - Home delivery requires dynamic matching of available riders, live status updates, and prevention of multi-claim race conditions.
6. **Gamification & Social Trust (US 23, 28):**
   - Farmer achievement badges and customer review loops post-delivery.

---

## 2. Proposed Architectural Paradigms

The Coding Assistant proposed three distinct structural architectures:

### Paradigm 1: Traditional Layered Monolith (3-Tier MVC)
- **Topology:** Single deployable unit; Presentation Layer (Controllers), Business Logic Layer (Services), Data Access Layer (ORM) over a single shared PostgreSQL database.
- **Data Persistence:** Unified relational schema with foreign keys connecting `users`, `insertions`, `boxes`, `orders`, `deliveries`, and `notifications`.
- **Strengths:** Rapid initial delivery, trivial local ACID transactions across domains, simple reporting queries.
- **Weaknesses:** Leaky domain boundaries, connection pool exhaustion during flash sales or third-party payment calls, lack of fault isolation (rider GPS updates or notification batching degrades checkout performance).

### Paradigm 2: Modular Monolith (Domain-Driven Design + In-Process Event Bus)
- **Topology:** Single deployable runtime organized into strictly isolated Domain Modules (`Identity`, `Catalog`, `Order`, `Delivery`, `Notification`) enforced by package/compilation boundaries. Cross-module communication strictly via Public Facades or Domain Events.
- **Data Persistence:** Schema-per-module in PostgreSQL (`identity`, `catalog`, `orders`, `deliveries`, `notifications`) + Redis for ephemeral state (cart hold leases, geospatial rider pings).
- **Strengths:** High domain cohesion, single-deployment operational simplicity, transactional outbox pattern decoupling core transactions from async side-effects, clear path to microservices without distributed overhead.
- **Weaknesses:** Requires continuous CI architecture linting to prevent boundary leaks; eventual consistency between in-app notifications and catalog updates.

### Paradigm 3: Event-Driven Microservices
- **Topology:** Independent microservices (`Identity Service`, `Catalog & Search Service`, `Order & Cart Service`, `Rider & Dispatch Service`, `Notification Service`) communicating via an asynchronous message mesh (Apache Kafka / RabbitMQ) and API Gateway.
- **Data Persistence:** Database-per-service pattern (PostgreSQL, Elasticsearch for faceted catalog, MongoDB/DynamoDB for notifications, Redis for locks).
- **Strengths:** Independent horizontal auto-scaling, fault domain isolation, specialized data stores per workload.
- **Weaknesses:** Extreme distributed complexity, two-phase commit avoidance requiring distributed Sagas and compensation logic, dual-write challenges (CDC / Debezium required), heavy infrastructure footprint.

---

## 3. Deep-Dive Technical Grilling & Defense

The Lead Architect systematically challenged the assistant across 5 critical engineering bottlenecks.

### Challenge 1: Concurrency Control & Race Conditions on Expiring Boxes
*Context:* Twenty concurrent customers attempt to purchase the final two expiring boxes of produce simultaneously.

- **Layered Monolith Bottleneck:**
  - Running `SELECT ... FOR UPDATE` acquires row-level locks. If multiple boxes are locked in non-deterministic order, PostgreSQL deadlocks occur (`SQLSTATE 40P01`).
  - Worse, holding a database connection open while making synchronous outbound HTTP requests to Stripe (latency 1–3s) causes database connection pool exhaustion (e.g., PgBouncer pool depletion), taking down unrelated endpoints.
- **Modular Monolith Concurrency Solution (Redis Lease + Optimistic Versioning):**
  - **Phase 1 (Atomic Lease in Redis):** Evaluates an atomic Lua script that decrements the stock counter and sets an expiring lease key (`box:lease:{box_id}:{order_id}`) with a 10-minute TTL.
  - **Phase 2 (Delayed Stripe Webhook Handling):** If a customer pays at minute 9:55 but Stripe's webhook arrives at minute 10:45 after the Redis TTL expired and the stock was returned:
    - PostgreSQL `orders` table uses optimistic locking (`version INT`).
    - Webhook attempts: `UPDATE orders SET status = 'PAID', version = version + 1 WHERE id = :id AND status = 'PENDING'`.
    - If the order was already marked `EXPIRED` by the lease reaper (`ROW_COUNT == 0`), the webhook handler detects the conflict, verifies if physical stock exists, and if depleted, triggers an automated refund via Stripe API (`stripe.refunds.create`) while notifying the user.
- **Microservices Saga Solution:**
  - Order Saga Orchestrator dispatches `ReserveBoxCommand` with an `idempotency_key`. The Catalog Service writes a temporary lease with an expiration timestamp. If the payment step times out, compensation commands (`ReleaseBoxReservation`) are replayed until acknowledged. An independent lease-sweeper cron runs in the Catalog Service to eliminate phantom inventory leaks.

---

### Challenge 2: Seasonal Booking State Machine & Deferred Payment
*Context:* Customers pre-order future harvests from the seasonal calendar (US 18, 21, 32). The farmer may take 3 to 7 days to accept or decline.

- **Payment Architecture:**
  - Standard credit card authorization holds expire after 7 days on major payment rails (Visa/Mastercard). Holding funds for weeks is financially and operationally unviable.
  - **Solution:** Two-Step Deferred Billing via saved payment methods (Stripe `SetupIntent`). At booking time, the customer's payment method is validated off-session without a hold.
  - When the farmer accepts, an automated off-session `PaymentIntent` is triggered.
  - **Declined Card Recovery:** If the card fails days later (expired card, insufficient balance), the booking enters a `PAYMENT_FAILED_GRACE_PERIOD` (24h). The customer receives an urgent push/SMS notification. If unpaid after 24h, the booking is automatically voided and the farmer is notified to re-list the harvest.
- **Accept vs. Cancel Race Condition:**
  - In the Modular Monolith, the `Order Module` owns the authoritative state machine. The transition query `UPDATE bookings SET status = :new_status WHERE id = :id AND status = 'PENDING'` ensures atomic single-winner execution at the SQL engine level. If the customer cancels 5ms before the farmer accepts, the farmer receives `409 Conflict: Booking cancelled by customer`.

---

### Challenge 3: Rider Dispatch, WebSockets & Preventing Thundering Herds
*Context:* Delivery orders must be matched with available riders (US 24–27, 34) without overloading the database with high-frequency status pings.

- **Preventing PostgreSQL WAL Bloat:**
  - High-frequency GPS pings and availability toggles are decoupled from relational storage. Transient rider locations are indexed in Redis using Geospatial structures (`GEOADD riders:locations <long> <lat> <rider_id>`), while rider availability is managed in an in-memory Redis Set.
  - Only durable lifecycle transitions (`ASSIGNED`, `PICKED_UP`, `DELIVERED`) produce writes in the PostgreSQL `deliveries` table.
- **Thundering Herd Mitigation:**
  - Instead of broadcasting available deliveries to all 50 nearby riders (which leads to 49 failed concurrent claims and high database thrashing), the Delivery Module implements an **Atomic Cascading Offer Protocol**:
    1. The dispatch engine identifies the top 3 nearest riders via `GEORADIUSBYMEMBER`.
    2. A targeted, exclusive 30-second offer is dispatched to Rider #1 via WebSocket.
    3. If rejected or timed out, the offer cascades sequentially to Rider #2.
    4. For broadcast scenarios, claim attempts pass through an atomic Redis lock (`SET delivery:claim:{id} {rider_id} NX EX 30`). Only the single winning claimant is permitted to execute the relational assignment transaction.

---

### Challenge 4: Large-Scale Subscription Fan-Out
*Context:* A farmer with 10,000 subscribers publishes a new produce insertion (US 19, 20, 35, 36).

- **Mitigation in Modular Monolith:**
  - **Transactional Outbox:** The HTTP endpoint writes the insertion and an event record into `common.outbox` within a single local transaction (< 5ms). The farmer receives an immediate `201 Created` response.
  - **Asynchronous Batch Processor:** A dedicated background worker consumes outbox events, pages subscriber IDs in chunks of 1,000, and performs bulk SQL inserts (`INSERT INTO notifications VALUES (...), (...)`) directly into the `notifications` schema. External push notifications (FCM / APNs) and emails are pushed into a rate-limited queue.
- **Architectural Scalability Threshold:**
  - The Modular Monolith handles up to **50,000–100,000 subscribers per insertion** using batched writes without impacting web performance.
  - Beyond 100,000 subscribers, WAL generation, buffer pool pollution, and IOPS consumption warrant extracting **only** the `Notification Module` into a standalone serverless/NoSQL worker (MongoDB/DynamoDB) without needing to dismantle the rest of the monolith.

---

## 4. Final Architectural Selection & Rationale

| Criterion | Layered Monolith | Modular Monolith (Selected) | Event-Driven Microservices |
| :--- | :--- | :--- | :--- |
| **Domain Boundary Integrity** | Low (High risk of tight coupling) | **High** (Enforced modular boundaries) | Absolute (Network isolation) |
| **Operational Overhead** | **Lowest** (Single DB, single app) | **Low** (Single binary, Postgres + Redis) | Very High (K8s, Kafka, Tracing) |
| **Transactional Simplicity** | High (ACID everywhere) | **High** (Local ACID + Outbox pattern) | Low (Sagas, compensating logic) |
| **Flash-Sale Concurrency** | Poor (DB lock contention) | **Excellent** (Redis atomic leases) | High (Partitioned message streams) |
| **Evolutionary Path** | Difficult rewrite required | **Seamless** (Extract modules as needed) | N/A (Already distributed) |

### Selected Architecture: **Modular Monolith**
The Modular Monolith was selected as the optimal architecture for E-Farmers. It combines the operational simplicity and cost-efficiency of a single deployment unit with the architectural rigor of Domain-Driven Design. It successfully isolates critical concerns (instant checkout vs. async notifications vs. rider dispatch) without inflicting premature distributed systems complexity on an early-stage regional marketplace.
