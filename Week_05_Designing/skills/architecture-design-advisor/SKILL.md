---
name: architecture-design-advisor
description: "Systematic architectural evaluation, multi-paradigm trade-off analysis, technical grilling, and production-grade Architecture Decision Record (ADR) generation for software systems."
---

# Architecture Design Advisor Skill

This skill guides an AI coding assistant and software engineering team through the complete software architecture design lifecycle: from raw user stories and functional requirements to multi-paradigm architectural evaluation, rigorous Socratic grilling, and drafting a production-ready Architecture Decision Record (ADR) with comprehensive diagrams, schemas, and operational runbooks.

---

## Workflow Overview

The architecture design workflow consists of 5 sequential phases:

```
┌────────────────────────────────────────────────────────┐
│ Phase 1: Requirements Ingestion & Driver Extraction     │
│ - Identify actors, roles, and stateful lifecycles      │
│ - Extract non-functional constraints & concurrency hotspots │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│ Phase 2: Tri-Paradigm Architectural Proposals          │
│ - Architecture A: Traditional Layered Monolith (3-Tier)│
│ - Architecture B: Modular Monolith (DDD / Bounded Ctx) │
│ - Architecture C: Event-Driven Microservices / Mesh    │
│ - Detailed structural topology & comparative matrix    │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│ Phase 3: Socratic Technical Grilling & Stress-Testing  │
│ - High-contention race conditions & inventory locking   │
│ - Distributed consistency & payment gateway webhooks   │
│ - Telemetry / high-frequency telemetry bottlenecks     │
│ - Fan-out storms & operational failure modes           │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│ Phase 4: Production-Grade ADR Formulation              │
│ - Industry-standard metadata, drivers, and options     │
│ - Mermaid component & architecture diagrams             │
│ - Mermaid state transition diagrams (state machines)   │
│ - Concrete relational DDL & in-memory key schemas      │
│ - End-to-end Mermaid sequence diagrams                 │
│ - Failure recovery runbooks & observability SLIs/SLOs  │
└──────────────────────────┬─────────────────────────────┘
                           ▼
┌────────────────────────────────────────────────────────┐
│ Phase 5: Verification & Quality Gate Audit             │
│ - Audit against the 10-point ADR production rubric     │
└────────────────────────────────────────────────────────┘
```

---

## Phase 1: Requirements Ingestion & Driver Extraction

When given a system description and user stories:
1. **Actor & Role Modeling:** Map all user personas and identify dynamic role transitions (e.g., User upgrading to Manager, Customer upgrading to Courier).
2. **Transactional vs. Ephemeral Boundaries:**
   - What operations require immediate ACID consistency (e.g., ticket purchasing, payment authorization, seat reservation)?
   - What operations can tolerate eventual consistency (e.g., category notifications, view counters, recommendation feeds)?
3. **High-Contention Hotspots:** Identify inventory bottlenecks where multiple concurrent users contend for the exact same resource (flash sales, pre-sale drops, expiring perishable goods).
4. **Asynchronous Lifecycles:** Map multi-step workflows that span external third parties (payment webhooks, email delivery, SMS, OAuth callbacks).

---

## Phase 2: Tri-Paradigm Architectural Proposals

For any system, always present three contrasting architectural alternatives across the coupling and distribution spectrum:

### 1. Traditional Layered Monolith (3-Tier MVC)
* **Structure:** Single deployable binary; Presentation Controllers $\rightarrow$ Service/Domain Layer $\rightarrow$ Shared Database Access Layer (ORM).
* **Data Model:** Unified relational database with direct foreign keys across all domain tables.
* **Evaluation Focus:** Rapid initial velocity, zero distributed transaction overhead vs. single-point-of-failure, database connection pool exhaustion, and lack of domain boundary enforcement.

### 2. Modular Monolith (Domain-Driven Design + Schema Isolation)
* **Structure:** Single deployable application partitioned into strictly segregated Bounded Contexts. Cross-context calls occur strictly via typed public interfaces (Facades) or an in-process asynchronous event bus.
* **Data Model:** Schema-per-module in a single database (e.g., `catalog.*`, `ordering.*`, `tickets.*`) with zero cross-schema foreign keys. Paired with Redis for volatile state (leases, locks).
* **Evaluation Focus:** High domain cohesion, prevention of architectural decay, low cloud infrastructure cost, with a frictionless future extraction path to microservices.

### 3. Event-Driven Microservices
* **Structure:** Autonomous microservices organized around business capabilities, fronted by an API Gateway and connected via an asynchronous event streaming broker (Kafka/RabbitMQ).
* **Data Model:** Database-per-service pattern (polyglot persistence).
* **Evaluation Focus:** Independent horizontal scaling, isolated fault domains vs. distributed Saga complexity, dual-write prevention (Outbox + CDC), network latency, and high operational tax (Kubernetes, distributed tracing).

---

## Phase 3: Socratic Technical Grilling & Stress-Testing

Do not settle for generic architectural descriptions. The assistant must be grilled (or proactively address) these low-level technical challenges:

1. **High-Contention Concurrency Control:**
   - How does the system handle 100 concurrent requests for the final remaining ticket or box?
   - Compare `SELECT ... FOR UPDATE` (deadlock and connection pool exhaustion risks) against atomic conditional SQL updates, Redis Lua leases with TTL, and distributed Saga reservations.
2. **Third-Party Payment & Delayed Webhook Races:**
   - How is the state machine reconciled if a payment gateway (Stripe/PayPal) webhook arrives 45 seconds late, after a cart lease has already expired?
   - Guarantee zero phantom sales through Optimistic Concurrency Control (OCC) and automated compensating refund workflows.
3. **Telemetric Write Amplification:**
   - High-frequency telemetry (GPS pings, availability toggles, view tracking) must not saturate the primary relational Write-Ahead Log (WAL).
   - Solution: Decouple ephemeral state into Redis or unlogged tables.
4. **Subscription / Notification Fan-Out Storms:**
   - Publishing an event to 10,000+ subscribers must never block core transaction threads.
   - Solution: Transactional Outbox pattern with asynchronous batched database inserts and rate-limited worker queues.
5. **Thundering Herd Avoidance:**
   - When scarce work or tickets become available, avoid broadcasting to all workers. Use serial cascading offers or atomic atomic test-and-set locks.

---

## Phase 4: Production-Grade ADR Specification

Every generated ADR must be exhaustive and include all the following structural sections:

### Required ADR Sections:
1. **Title & Metadata:** ADR ID, Status (Proposed/Accepted/Deprecated), Date, Deciders, Technical Context.
2. **Context & Problem Statement:** Domain background, user story requirements, non-functional constraints.
3. **Decision Drivers:** Measurable factors that govern the decision (velocity, cost, reliability, latency, maintainability).
4. **Considered Options:** Explicit summary of all evaluated alternatives with rationale for rejection.
5. **Decision Outcome:** Chosen architecture, architectural invariants, bounded contexts, and communication rules.
6. **Architectural Component Diagram:** High-level Mermaid diagram (`graph TD`) displaying clients, gateway, modules, storage tiers, and external integrations.
7. **Core State Machines:** Detailed Mermaid state diagrams (`stateDiagram-v2`) for all multi-step asynchronous business lifecycles.
8. **Concrete Database Schemas (DDL):** Full SQL `CREATE SCHEMA` and `CREATE TABLE` definitions including indexes, constraints, and versioning columns (`version INT`).
9. **In-Memory & Cache Schemas:** Specific key naming conventions, Redis data types (`String`, `Set`, `Geo`), and TTL policies.
10. **End-to-End Sequence Diagram:** Comprehensive Mermaid sequence diagram (`sequenceDiagram`) tracing high-contention workflows across user, backend, database, cache, and third-party APIs.
11. **Failure Modes & Operational Runbook:** Specific recovery protocols for component crashes (e.g., Redis outage fail-closed policy, worker dropout detection watchdog).
12. **Observability SLIs/SLOs:** Quantifiable metrics, target SLAs, alert thresholds, and remediation runbooks.

---

## Phase 5: Verification & Quality Gate Audit

Before finalizing an architecture proposal or ADR, verify that:
- [ ] No cross-schema foreign keys or raw cross-module joins are proposed in modular architectures.
- [ ] External HTTP calls (payment gateways, emails) are quarantined outside database transaction blocks.
- [ ] High-contention resources have explicit lease expiration and compensation mechanisms.
- [ ] Every state machine accounts for timeouts, cancellations, and payment failures.
- [ ] All Mermaid diagrams render valid syntax.
- [ ] Quantitative SLIs/SLOs are defined for operational observability.
