# Task 2: Architecture Decision Record (ADR) & Review Dialogue

**Project:** E-Farmers (Multi-Sided Agricultural Marketplace & On-Demand Delivery Platform)  
**System Specification:** `project/AI4SE_Labs_2026/Week_05_Designing/Tasks/data/EFarmers.txt` (36 User Stories)  
**Session Roles:**
- **Lead Software Architect (Interviewer / Reviewer):** Primary Agent (representing student Dmitry Cherkes)
- **Senior Systems Architect & Coding Assistant (Author):** Subagent (`arch_assistant`)
- **Document Output:** Record of Review Dialogue + Final Production-Grade Architecture Decision Record (ADR-001)

---

# Part 1: Record of Conversation & Iterative Review

### 1.1 Initial ADR Prompting
**Lead Architect:**
> "Based on our architectural exploration and grilling in Task 1, we have chosen Architecture 2: Modular Monolith (DDD with Schema Isolation & Redis Integration) as our target architecture for E-Farmers. Please draft our first version of the Architecture Decision Record (ADR-001) following standard industry format: Title/Metadata, Context & Problem Statement, Decision Drivers, Considered Options, Decision Outcome, Consequences, and an Architecture Overview Component Diagram."

**Coding Assistant:**
> *(Delivered initial draft covering high-level bounded contexts, module facade rules, and a baseline Mermaid component diagram).*

---

### 1.2 Lead Architect's In-Depth Critique
Upon inspecting the initial draft, the Lead Architect conducted a critical technical review, identifying major operational and architectural gaps:

1. **Missing Concrete State Machines:**
   - E-Farmers requires two distinct asynchronous lifecycles:
     - The Seasonal Harvest Booking lifecycle (US 18, 21, 32) from initial pre-order $\rightarrow$ farmer approval $\rightarrow$ off-session deferred Stripe charge $\rightarrow$ confirmation/cancellation.
     - The Order & On-Demand Delivery lifecycle (US 14–17, 25–27, 34) from atomic cart lease $\rightarrow$ Stripe checkout $\rightarrow$ cascading rider dispatch offer $\rightarrow$ pickup $\rightarrow$ delivery completion.
   - Demanded formal Mermaid state diagrams (`stateDiagram-v2`) and transition matrices.
2. **Lack of Concrete Schema Definitions (DDL):**
   - Demanded exact PostgreSQL DDL definitions across the isolated schemas:
     - `catalog.insertions` and `catalog.boxes` with expiration constraints and optimistic locking `version` columns.
     - `ordering.orders` and `ordering.order_items`.
     - `booking.booking_requests`.
     - `delivery.delivery_jobs`.
     - `common.outbox_events` with JSONB payloads and idempotency keys.
   - Demanded exact Redis key structures and data types for inventory leases and rider geospatial tracking.
3. **End-to-End Sequence Diagram:**
   - Demanded a comprehensive Mermaid sequence diagram (`sequenceDiagram`) detailing high-contention checkout: Customer checkout $\rightarrow$ Redis atomic lease $\rightarrow$ Stripe payment $\rightarrow$ Webhook callback $\rightarrow$ Transactional Outbox write $\rightarrow$ Async Rider dispatch.
4. **Failure Modes & Operational Runbook:**
   - Demanded explicit failure recovery protocols for:
     a) Redis crash/outage (Fail-closed inventory policy vs. DB locking fallback).
     b) Rider dropout mid-delivery (watchdog cron, dead-man detection, escalation to customer service).
   - Demanded quantitative Observability SLIs/SLOs (Outbox processing lag, Redis memory thresholds, oversell rate).

---

### 1.3 Assistant Revision & Final Acceptance
The Coding Assistant resolved all four critique areas, generating the complete production-grade ADR presented below.

---

# Part 2: Final Architecture Decision Record (ADR-001)

# Architecture Decision Record (ADR-001)

## Title: Modular Monolith Architecture for E-Farmers Multi-Sided Agricultural Platform

* **Document ID:** ADR-001
* **Status:** Accepted
* **Date:** 2026-11-01
* **Deciders:** Dmitry Cherkes (Lead Software Architect), AI Systems Architecture Assistant
* **Technical Context:** AI4SE Lab Week 05 — E-Farmers System (36 User Stories)

---

## 1. Context and Problem Statement

E-Farmers is a multi-sided marketplace connecting local agricultural producers (Farmers), consumers (Customers), and courier agents (Riders). The platform supports 36 core user stories across four primary workflow categories:
1. **Dynamic Multi-Role Identities (US 1–3, 6, 12, 24, 29, 30):** Customers can self-upgrade to Farmers or Riders without fragmenting user identities.
2. **Perishable Catalog & Seasonal Booking (US 4, 7–11, 18, 21, 31, 32):** High-read seasonal harvest calendar, pre-orders with farmer acceptance workflows, and short shelf-life expiring boxes requiring strict inventory locking.
3. **Cart Checkout & Payment Gateway (US 14–17, 22, 33):** High-contention flash sales for expiring produce, atomic cart leases, and asynchronous Stripe/PayPal payment webhooks.
4. **On-Demand Rider Logistics & Subscriptions (US 19, 20, 25–28, 34–36):** Geolocated rider dispatching with live availability, thundering herd prevention, and subscriber notification fan-outs of up to 50,000+ recipients.

The business requires maximum engineering velocity with minimal cloud infrastructure costs, absolute transactional integrity for financial and inventory operations, and a clean evolutionary path to extract high-throughput subsystems as the platform scales.

---

## 2. Decision Drivers

* **Operational Simplicity & Cost:** Avoid premature distributed systems overhead (Kubernetes, Kafka, distributed tracing, network serialization).
* **Strict Domain Isolation:** Bounded Contexts must be structurally enforced via package encapsulation and schema isolation to prevent architectural decay.
* **Transactional Reliability (ACID):** Local transactions for cart checkout, payments, and booking acceptance without two-phase commit protocols.
* **Low Latency for High-Contention Operations:** Sub-millisecond inventory leasing and geospatial rider dispatching.
* **Evolutionary Readiness:** Strict schema-per-context design allows future extraction of high-load modules (e.g., Rider Dispatch or Notifications) into microservices with zero database restructuring.

---

## 3. Considered Options

1. **Option 1: Traditional Layered Monolith (3-Tier MVC)** — *Rejected.* Lack of domain boundaries leads to cross-table joins, locking deadlocks, and connection pool starvation during flash sales.
2. **Option 2: Modular Monolith (DDD + Schema Isolation + Redis Integration)** — *[Accepted]*
3. **Option 3: Event-Driven Microservices** — *Rejected.* Premature optimization. Distributed Sagas, eventual consistency edge cases, and massive operational tax are excessive for early-to-mid stage scale.

---

## 4. Decision Outcome

**Accepted Option: Modular Monolith Architecture**

### 4.1 Bounded Contexts & Module Invariants
The system is constructed as a single deployable application partitioned into six autonomous modules:
1. `Identity Module`: User authentication, credentials, OAuth2, and role transitions (`CUSTOMER`, `FARMER`, `RIDER`).
2. `Catalog Module`: Farmer insertions, perishable boxes, expiration tracking, and seasonal harvest calendar.
3. `Booking Module`: Seasonal pre-orders, farmer approval workflows, and harvest reservation state machines.
4. `Order Module`: Shopping cart, checkout orchestration, Stripe payment gateway coordination, and inventory leases.
5. `Delivery Module`: Rider availability, geospatial proximity matching, cascading dispatch offers, and delivery milestone tracking.
6. `Notification Module`: Subscriber graphs, in-app notification inbox, mobile push (FCM/APNs), and farmer achievement badges.

### 4.2 Architectural Rules of Engagement
1. **Module Autonomy:** Modules communicate across boundaries exclusively via typed Public Facades (synchronous read/validation calls) or the Transactional Outbox (asynchronous domain events). Direct cross-module internal class or repository access is blocked by compiler and architectural linter rules (e.g., ArchUnit / Nx boundaries).
2. **Database Isolation:** Single PostgreSQL instance with strict **Schema-per-Module**. **No cross-schema foreign keys or cross-schema SQL joins are permitted.**
3. **Dual-Tier Storage Strategy:**
   - **Durable Layer (PostgreSQL):** All authoritative business state, financial records, and transactional outbox events.
   - **Ephemeral Layer (Redis):** Short-lived inventory hold leases (10-minute TTL) and high-frequency rider geospatial coordinates (`GEOADD`).

---

## 5. Architectural Structure & Component Diagram

```mermaid
graph TD
    Client[Web & Mobile Clients] -->|HTTPS / WSS| ALB[Application Load Balancer]
    
    subgraph Modular_Monolith_Process [Single Deployable Modular Monolith]
        ALB --> Gateway[Edge Routing & Auth Filter]
        
        Gateway --> IdMod[Identity Module]
        Gateway --> CatMod[Catalog Module]
        Gateway --> BookMod[Booking Module]
        Gateway --> OrdMod[Order & Checkout Module]
        Gateway --> DelMod[Delivery Module]
        Gateway --> NotMod[Notification Module]
        
        OrdMod -.->|Sync Facade| CatMod
        BookMod -.->|Sync Facade| CatMod
        
        OrdMod -->|Local Write| Outbox[(Transactional Outbox)]
        CatMod -->|Local Write| Outbox
        BookMod -->|Local Write| Outbox
        
        Outbox -->|Asynchronous Poller| EventBus[In-Process Event Bus]
        
        EventBus --> DelMod
        EventBus --> NotMod
    end
    
    subgraph Storage_Tier [Data Storage Tier]
        Modular_Monolith_Process --> Postgres[(PostgreSQL Instance)]
        Postgres --- S1[schema: identity]
        Postgres --- S2[schema: catalog]
        Postgres --- S3[schema: booking]
        Postgres --- S4[schema: ordering]
        Postgres --- S5[schema: delivery]
        Postgres --- S6[schema: notification]
        Postgres --- S7[schema: common_outbox]
        
        Modular_Monolith_Process --> Redis[(Redis Cache & Geo Engine)]
    end
    
    subgraph Third_Party [External Integrations]
        OrdMod --> Stripe[Stripe API / Webhooks]
        NotMod --> FCM[Firebase Cloud Messaging]
        IdMod --> OAuth[OAuth2 Providers]
    end
```

---

## 6. Core Asynchronous State Machines

### 6.1 Seasonal Harvest Booking Lifecycle (US 18, 21, 32)
```mermaid
stateDiagram-v2
    [*] --> SUBMITTED: Customer books from calendar
    SUBMITTED --> DECLINED: Farmer rejects request
    SUBMITTED --> CANCELLED_BY_CUSTOMER: Customer cancels before acceptance
    
    SUBMITTED --> ACCEPTED_PENDING_PAYMENT: Farmer accepts request
    
    state ACCEPTED_PENDING_PAYMENT {
        [*] --> CHARGING_SAVED_CARD
        CHARGING_SAVED_CARD --> PAYMENT_CONFIRMED: Off-session Stripe charge succeeds
        CHARGING_SAVED_CARD --> PAYMENT_FAILED_GRACE_PERIOD: Card declined / expired
        PAYMENT_FAILED_GRACE_PERIOD --> PAYMENT_CONFIRMED: Customer updates card within 24h
        PAYMENT_FAILED_GRACE_PERIOD --> AUTO_CANCELLED: 24h grace period expires
    }
    
    PAYMENT_CONFIRMED --> ORDER_CREATED: Booking converted to Order
    ORDER_CREATED --> [*]
    DECLINED --> [*]
    CANCELLED_BY_CUSTOMER --> [*]
    AUTO_CANCELLED --> [*]
```

### 6.2 Order & On-Demand Delivery Lifecycle (US 14–17, 25–27, 34)
```mermaid
stateDiagram-v2
    [*] --> CART_LEASED: Redis 10-min reservation acquired
    CART_LEASED --> PAYMENT_PROCESSING: Customer initiates Stripe checkout
    CART_LEASED --> LEASE_EXPIRED: 10-min TTL expires without payment
    
    PAYMENT_PROCESSING --> PAID: Stripe webhook confirms payment
    PAYMENT_PROCESSING --> FAILED: Payment declined / user abandons
    
    PAID --> DISPATCH_PENDING: Order converted, delivery job created
    
    state DISPATCH_PENDING {
        [*] --> TARGETED_OFFER: 30s exclusive offer to nearest rider
        TARGETED_OFFER --> OFFER_TIMEOUT: Rider rejects or 30s elapsed
        OFFER_TIMEOUT --> TARGETED_OFFER: Cascades to next nearest rider
        OFFER_TIMEOUT --> BROADCAST_FALLBACK: Exhausted top 3 -> broadcast
    }
    
    TARGETED_OFFER --> RIDER_ASSIGNED: Rider accepts offer
    BROADCAST_FALLBACK --> RIDER_ASSIGNED: First rider claims atomic Redis lock
    
    RIDER_ASSIGNED --> PICKED_UP_AT_FARM: Rider confirms farm pickup
    PICKED_UP_AT_FARM --> DELIVERED: Rider confirms delivery to customer
    DELIVERED --> [*]
    LEASE_EXPIRED --> [*]
    FAILED --> [*]
```

---

## 7. Concrete Database DDL Schemas & Storage Design

### 7.1 PostgreSQL Schema Partitioning

```sql
-- 1. CATALOG SCHEMA: Perishable inventory with optimistic versioning
CREATE SCHEMA IF NOT EXISTS catalog;

CREATE TABLE catalog.insertions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farmer_id UUID NOT NULL,
    title VARCHAR(255) NOT NULL,
    description TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

CREATE TABLE catalog.boxes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    insertion_id UUID NOT NULL,
    name VARCHAR(255) NOT NULL,
    price_cents INT NOT NULL CHECK (price_cents > 0),
    stock_quantity INT NOT NULL CHECK (stock_quantity >= 0),
    expires_at TIMESTAMP WITH TIME ZONE NOT NULL,
    status VARCHAR(32) NOT NULL DEFAULT 'AVAILABLE', -- 'AVAILABLE', 'RESERVED', 'EXPIRED'
    version INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
CREATE INDEX idx_boxes_expiring ON catalog.boxes (status, expires_at) WHERE status = 'AVAILABLE';

-- 2. ORDERING SCHEMA: Orders and checkout items
CREATE SCHEMA IF NOT EXISTS ordering;

CREATE TABLE ordering.orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id UUID NOT NULL,
    total_cents INT NOT NULL,
    status VARCHAR(32) NOT NULL DEFAULT 'PENDING', -- 'PENDING', 'PAID', 'EXPIRED', 'REFUNDED'
    delivery_type VARCHAR(32) NOT NULL, -- 'HOME_DELIVERY', 'FARM_PICKUP'
    payment_intent_id VARCHAR(255),
    version INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    paid_at TIMESTAMP WITH TIME ZONE
);

CREATE TABLE ordering.order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL,
    box_id UUID NOT NULL,
    unit_price_cents INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0)
);

-- 3. BOOKING SCHEMA: Seasonal harvest pre-orders
CREATE SCHEMA IF NOT EXISTS booking;

CREATE TABLE booking.booking_requests (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id UUID NOT NULL,
    farmer_id UUID NOT NULL,
    seasonal_crop_name VARCHAR(255) NOT NULL,
    requested_date DATE NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    status VARCHAR(32) NOT NULL DEFAULT 'SUBMITTED', 
    stripe_setup_intent_id VARCHAR(255),
    version INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    responded_at TIMESTAMP WITH TIME ZONE
);

-- 4. DELIVERY SCHEMA: Courier dispatch tracking
CREATE SCHEMA IF NOT EXISTS delivery;

CREATE TABLE delivery.delivery_jobs (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL,
    pickup_address TEXT NOT NULL,
    delivery_address TEXT NOT NULL,
    assigned_rider_id UUID,
    status VARCHAR(32) NOT NULL DEFAULT 'PENDING_DISPATCH', -- 'PENDING_DISPATCH', 'OFFERED', 'ASSIGNED', 'PICKED_UP', 'DELIVERED', 'FAILED'
    offered_rider_id UUID,
    offer_expires_at TIMESTAMP WITH TIME ZONE,
    version INT NOT NULL DEFAULT 1,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    delivered_at TIMESTAMP WITH TIME ZONE
);

-- 5. COMMON TRANSACTIONAL OUTBOX: Dual-write prevention
CREATE SCHEMA IF NOT EXISTS common;

CREATE TABLE common.outbox_events (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    aggregate_type VARCHAR(64) NOT NULL,
    aggregate_id UUID NOT NULL,
    event_type VARCHAR(64) NOT NULL,
    payload JSONB NOT NULL,
    idempotency_key VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    processed_at TIMESTAMP WITH TIME ZONE,
    retry_count INT NOT NULL DEFAULT 0
);
CREATE INDEX idx_unprocessed_outbox ON common.outbox_events (created_at) WHERE processed_at IS NULL;
```

### 7.2 Redis Key Schema & Data Types
1. **Inventory Hold Lease:**
   - Key: `box:lease:{box_id}:{order_id}`
   - Type: String (`"HELD"`), TTL: 600s (10 minutes).
   - Decrement Script Key: `box:stock:{box_id}` (Integer counter).
2. **Rider Geospatial Tracking:**
   - Key: `riders:locations`
   - Type: Geospatial Index (`GEOADD riders:locations <long> <lat> <rider_id>`).
   - TTL: Updated via 15-second heartbeat pings; expired members removed automatically.
3. **Rider Availability Set:**
   - Key: `riders:available`
   - Type: Set (`SADD riders:available <rider_id>`).
4. **Atomic Delivery Claim Lock:**
   - Key: `lock:delivery:claim:{delivery_job_id}`
   - Type: String with `NX EX 30` (stores winning `rider_id`).

---

## 8. High-Contention Checkout Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Customer
    participant OrderMod as Order Module
    participant Redis as Redis Cache
    participant Stripe as Stripe Gateway
    participant Postgres as PostgreSQL DB
    participant OutboxWorker as Outbox Worker
    participant DeliveryMod as Delivery Module
    participant Rider as Assigned Rider

    Customer->>OrderMod: POST /api/checkout (cartItems)
    OrderMod->>Redis: Execute Lua Script (Atomically check stock & acquire lease)
    alt Stock Unavailable
        Redis-->>OrderMod: Return 0 (Out of Stock)
        OrderMod-->>Customer: 409 Conflict (Expiring box already sold)
    else Stock Leased
        Redis-->>OrderMod: Return 1 (Stock Leased, 10m TTL)
        OrderMod->>Stripe: Create PaymentIntent (amount, client_reference_id=orderId)
        Stripe-->>OrderMod: Client Secret returned
        OrderMod->>Postgres: INSERT INTO ordering.orders (status='PENDING')
        OrderMod-->>Customer: Return PaymentIntent client secret (Modal opens)
    end

    Customer->>Stripe: Complete Card Payment (3DS Confirmation)
    Stripe->>OrderMod: POST /api/payments/webhook (payment_intent.succeeded)
    
    critical Atomic Order Finalization
        OrderMod->>Postgres: BEGIN TRANSACTION
        OrderMod->>Postgres: UPDATE ordering.orders SET status='PAID', version=version+1 WHERE id=orderId
        OrderMod->>Postgres: UPDATE catalog.boxes SET stock_quantity=stock_quantity-1 WHERE id=boxId
        OrderMod->>Postgres: INSERT INTO common.outbox_events (event_type='OrderPaidEvent')
        OrderMod->>Postgres: COMMIT TRANSACTION
    end
    
    OrderMod->>Redis: DEL box:lease:{boxId}:{orderId} (Release temporary lease)
    OrderMod-->>Stripe: 200 OK (Webhook Acknowledged)
    
    OutboxWorker->>Postgres: Poll unprocessed outbox events
    OutboxWorker->>DeliveryMod: Dispatch OrderPaidEvent via In-Process Bus
    DeliveryMod->>Postgres: INSERT INTO delivery.delivery_jobs (status='PENDING_DISPATCH')
    DeliveryMod->>Redis: GEORADIUS riders:locations 5km (Find closest available rider)
    DeliveryMod->>Rider: Send Targeted Offer via WebSocket (30s window)
```

---

## 9. Failure Modes & Operational Runbook

### 9.1 Failure Scenario A: Redis Outage / Crash
* **Impact:** Cart lease Lua scripts fail; rider geospatial lookups return errors.
* **Resilience Policy: Fail Closed on Inventory, Graceful Degradation on Riders.**
  1. **Inventory Reservation (Fail Closed):** To prevent catastrophic overselling of perishable inventory, the Order Module falls back to direct database pessimistic locking:
     `SELECT stock_quantity FROM catalog.boxes WHERE id = ? FOR UPDATE;`
     This incurs higher latency (~50ms) but preserves data consistency until Redis recovers.
  2. **Rider Dispatch (Graceful Degradation):** Rider locations fall back to the most recent static home address stored in `delivery.rider_profiles` in PostgreSQL, broadcasting delivery offers via push notifications rather than real-time GPS proximity.
  3. **Recovery:** Sentinel/Cluster auto-failover replaces the Redis master within 15 seconds. Once healthy, cache warming re-seeds active stock counters from `catalog.boxes`.

### 9.2 Failure Scenario B: Rider Dropout Mid-Delivery
* **Problem:** A rider claims a delivery, picks up produce at the farm, but goes offline, crashes, or fails to deliver within the SLA window (2 hours).
* **Automated Dead-Man Detection:**
  1. A background watchdog cron runs every 5 minutes:
     ```sql
     SELECT * FROM delivery.delivery_jobs 
     WHERE status = 'PICKED_UP' AND updated_at < NOW() - INTERVAL '90 MINUTES';
     ```
  2. If detected, state transitions to `DELIVERY_AT_RISK`, triggering an automated SMS prompt to the rider: *"Are you encountering an issue with delivery #123?"*
  3. If no confirmation within 15 minutes (at the 2-hour boundary):
     - Job status transitions to `DELIVERY_FAILED_ESCALATED`.
     - An alert event is published to the `Notification Module` to notify customer support and the customer.
     - An automated compensation voucher or full refund is prepared for the customer, and the rider profile availability is locked pending investigation.

### 9.3 Operational Observability & SLIs/SLOs

| Metric / Indicator | Target SLA | Alert Threshold | Remediation Action |
| :--- | :--- | :--- | :--- |
| **Outbox Processing Lag** | < 1,000 ms | > 5,000 ms for 2 min | Auto-scale outbox consumer threads; check DB lock contention |
| **Redis Memory Consumption** | < 70% | > 85% capacity | Evict non-essential keys; upgrade Redis node memory tier |
| **Payment Webhook Errors** | < 0.1% | > 1% in 5 min | Check Stripe API status, rotate webhook secrets, inspect dead-letter logs |
| **Expiring Box Oversell Rate** | 0.00% | > 0 incidents | Strict invariant violation; inspect OCC version conflicts |
| **Rider Proximity Latency** | < 50 ms | > 200 ms | Re-index Redis GEO keys; purge stale rider location entries |
