# BillFlow

A recurring billing & subscriptions platform: customers subscribe to plans and the
system generates recurring charges on a billing cycle, driving each charge through its
lifecycle (pending → paid → overdue → canceled). The same domain is implemented in two
JVM backends — Spring Boot and Grails/Groovy.

## Architecture

A monorepo: two co-primary backend services plus a plain-JS frontend.

```
billflow/
  backend/
    spring-service/   # Spring Boot 4.1.0 (Java 25)
    grails-service/   # Apache Grails 7.0.4 / Groovy 4 (Java 17)
  frontend/           # plain HTML/CSS/JS — no framework
```

The services are built from scratch and communicate over REST; the frontend consumes the
Spring API. Full rationale and decision records: [ARCHITECTURE.md](ARCHITECTURE.md).

## Tech Stack

**Core**

| Layer | Technology |
|---|---|
| Spring service | Java 25 · Spring Boot 4.1.0 (Spring Framework 7) · Maven · JPA/Hibernate · Flyway |
| Grails service | Java 17 LTS · Apache Grails 7.0.4 · Groovy 4 · Gradle · GORM |
| Database | PostgreSQL |
| Testing | JUnit 5 · Mockito · Testcontainers (Spring) · Spock (Grails) |

**Value-add**

JWT auth · dunning · invoices · payment splits · Springdoc OpenAPI · Docker/Compose ·
GitHub Actions · Kafka · Valkey cache · Resilience4j · Micrometer/Prometheus/Grafana · Quartz.

## Getting Started

> The services are built incrementally; not every module exists yet.

Prerequisites:

- **JDK 25** (Eclipse Temurin) — for the Spring service.
- **JDK 17 LTS** (Eclipse Temurin) — for the Grails service (Grails 7's baseline).
- **Docker Desktop** — for PostgreSQL and local infra.
- **SDKMAN** — for installing Grails / Groovy.

Run the Spring service:

```bash
cd backend/spring-service
./mvnw spring-boot:run
```

Run the Grails service (once implemented):

```bash
cd backend/grails-service
./gradlew bootRun
```

Serve the frontend: open `frontend/index.html` in a browser (or any static server).

## License

TBD.
