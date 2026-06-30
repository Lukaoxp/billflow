# Architecture

This document captures the high-level design of BillFlow and the key decisions
behind it, recorded as lightweight ADRs (Architecture Decision Records).

## Overview

BillFlow is a recurring-billing system built as a monorepo: two co-primary backend
services and a frontend.

```
┌─────────────┐    REST    ┌──────────────────────────┐
│  frontend   │ ──────────▶│  backend/spring-service  │
│ HTML/CSS/JS │            │  Spring Boot 4.1 · Java25│
└─────────────┘            └──────┬──────────┬────────┘
                                  │ REST      │
                                  ▼           ▼
                   ┌──────────────────┐  ┌──────────┐
                   │ grails-service   │  │PostgreSQL│
                   │ Grails 7·Groovy4 │  │(Spring)  │
                   └────────┬─────────┘  └──────────┘
                            ▼
                      ┌──────────┐
                      │PostgreSQL│
                      │ (Grails) │
                      └──────────┘
```

Both services implement the **same billing domain** from scratch, in two different
JVM frameworks. Neither is "legacy" — the project deliberately exercises a stack
where new work happens in both Spring Boot and Grails/Groovy. The Spring service is
built first, end to end; the Grails service follows and integrates over REST. The
frontend consumes the Spring API.

## Repository layout

```
billflow/
  backend/
    spring-service/   # Spring Boot 4.1.0 (Spring Framework 7), Java 25, Maven
    grails-service/   # Apache Grails 7.0.4, Groovy 4, Java 17 LTS, Gradle
  frontend/           # plain HTML/CSS/JS — no framework
```

## Domain Model (core)

Deliberately lean — four entities. Advanced billing is layered on later (see ADR-007).

- **Customer** — the payer.
- **Plan** — a priced, recurring offering (amount + billing interval).
- **Subscription** — a Customer's active enrollment in one Plan; drives recurring charge generation.
- **Charge** — a single billing event for one cycle, with a status: `PENDING → PAID → OVERDUE → CANCELED`.

```
Customer 1 ──* Subscription *── 1 Plan
                   │
                   └─ generates ─> Charge   (one per billing cycle)
```

## Decision Records

### ADR-001 — Monorepo with two co-primary backend services
**Status:** accepted.
**Context:** the stack runs both Spring Boot and Grails/Groovy as first-class
backends. The same domain is implemented in each to compare the two frameworks
directly.
**Decision:** one repository with `backend/spring-service`, `backend/grails-service`,
and `frontend/`. The two services are independently buildable and talk over REST.
**Consequence:** a network boundary and two build tools to manage, but realistic
service-to-service integration and a clean side-by-side comparison of the frameworks.

### ADR-002 — Spring service: Spring Boot 4.1 on Java 25 with Maven
**Status:** accepted.
**Decision:** Java 25 (Eclipse Temurin) with Maven via the wrapper; Spring Boot 4.1.0
(Spring Framework 7).
**Rationale:** current stable Boot; the parent BOM manages dependency versions. Note
Boot 4 renamed `spring-boot-starter-web` → `spring-boot-starter-webmvc` and split the
monolithic test starter into per-module test starters.

### ADR-003 — Grails service: Grails 7 on Java 17 with Gradle (two-JDK setup)
**Status:** accepted.
**Context:** Apache Grails 7.0.4 runs on Groovy 4 and baselines on Java 17; Groovy
trails the newest JDKs, so the Grails service does not run on Java 25.
**Decision:** the Grails service targets Java 17 LTS with Gradle, while the Spring
service targets Java 25. Each repo pins its own JDK via the build toolchain.
**Consequence:** two JDKs to manage, but each service runs on a version proven for its
framework.

### ADR-004 — PostgreSQL + Flyway
**Status:** accepted.
**Decision:** PostgreSQL as the database; Flyway for versioned, forward-only migrations
on the Spring side (GORM manages schema on the Grails side).
**Rationale:** migrations are explicit and reviewable; PostgreSQL is a common production
choice for this kind of system.

### ADR-005 — Plain HTML/CSS/JS frontend, no framework
**Status:** accepted.
**Decision:** the frontend is plain HTML/CSS/JS with the Fetch API.
**Rationale:** keeps the focus on the backend services and on understanding what a
framework would abstract away.

### ADR-006 — Recurring billing via scheduled generation
**Status:** accepted.
**Decision:** a scheduled job advances subscriptions and generates due Charges, rather
than generating all future charges up front.
**Rationale:** charges reflect current subscription state at billing time; supports
mid-cycle changes.

### ADR-007 — Advanced capabilities deferred to value-add
**Status:** accepted.
**Decision:** the core is the four-entity billing loop in both services. Dunning (retry
on failed charges), invoices, payment splits, JWT auth, request idempotency, API docs
(OpenAPI), and infrastructure (Docker, Kafka, Valkey cache, Resilience4j, Prometheus/
Grafana, Quartz, CI/CD) are **value-add**, added only after the core runs.
**Rationale:** depth on the two frameworks first; breadth later, optionally.

---

New decisions are appended here as ADR-00N with status `proposed` / `accepted` /
`superseded`.
