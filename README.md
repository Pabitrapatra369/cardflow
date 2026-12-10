# CardFlow 💳

**Credit card transaction microservices built with Java 21 and Spring Boot.**

CardFlow is a small credit card platform: it manages cards and authorizes card transactions against the available credit limit. It's built as two Spring Boot microservices, with a focus on the problems real payment systems have to solve: **duplicate requests, concurrent updates to the same balance, and a dependency that is slow or down**.

> 🚧 **Status: in progress.** Built step by step; the [roadmap](#roadmap) shows what's done and what's next.

---

## Architecture

```mermaid
flowchart LR
    Client([Client / API consumer])
    subgraph CardFlow
        TS[transaction-service<br/>:8082]
        CS[card-service<br/>:8081]
    end
    TDB[(PostgreSQL<br/>transactions)]
    CDB[(PostgreSQL<br/>cards)]

    Client -->|POST /transactions<br/>Idempotency-Key| TS
    Client -->|card management| CS
    TS -->|REST: check card + reserve limit<br/>timeout · retry · circuit breaker| CS
    TS --> TDB
    CS --> CDB
```

**Transaction authorization flow**
1. The client sends `POST /api/v1/transactions` with an `Idempotency-Key` header.
2. transaction-service checks whether that key was already processed. If so, it returns the stored response and does **not** charge again.
3. It calls card-service to verify the card is `ACTIVE` and has enough available limit, protected by a **timeout, retry, and circuit breaker**.
4. card-service reserves the amount using **optimistic locking** (`@Version`), so two concurrent transactions can't overspend the same limit.
5. The transaction is saved as `APPROVED` or `DECLINED` and the response is returned.

## Services

| Service | Port | Responsibility | Main endpoints |
|---|---|---|---|
| **card-service** | 8081 | Cards, status, credit limit | `POST /api/v1/cards` · `GET /api/v1/cards/{id}` · `GET /api/v1/cards?customerId=&page=&size=` · `PATCH /api/v1/cards/{id}/status` · `POST /api/v1/cards/{id}/reservations` |
| **transaction-service** | 8082 | Authorizes and records transactions | `POST /api/v1/transactions` · `GET /api/v1/transactions/{id}` · `GET /api/v1/transactions?cardId=&from=&to=&page=&size=` |

Each service owns its own database (**database per service**); they communicate only through REST APIs.

## Key design decisions

| Problem | Decision | Why |
|---|---|---|
| A client retries after a timeout and the customer gets charged twice | **Idempotency-Key** header; the key and its response are stored with a unique constraint | Retries become safe: same key, same result, one charge |
| Two transactions on the same card at the same moment overspend the limit | **Optimistic locking** (`@Version`) on the card's available limit, with retry on conflict | No DB locks held during the request; conflicts are rare and handled cleanly |
| card-service is slow or down | **Resilience4j** timeout + retry (with backoff) + circuit breaker; fallback declines with a clear reason | Fails fast instead of piling up threads; recovers automatically |
| Invalid input reaches the business logic | Bean Validation (`@Valid`) on DTOs + `@RestControllerAdvice` returning a consistent error body | One error format across services; entities never exposed directly |
| Card numbers are sensitive | Only masked numbers (`**** **** **** 1234`) in responses and logs | A basic PCI-style habit |
| Two services in one repo | **Gradle multi-project build** (`settings.gradle` includes both) | One command builds and tests everything; shared versions |

## Tech stack

Java 21 · Spring Boot 3 · Spring Web · Spring Data JPA (Hibernate) · PostgreSQL · Flyway · Resilience4j · springdoc-openapi (Swagger UI) · JUnit 5 · Mockito · Gradle · Docker Compose

## Project structure

```
cardflow/
├── settings.gradle          # includes card-service and transaction-service
├── build.gradle             # shared configuration
├── docker-compose.yml       # PostgreSQL for local development
├── card-service/
│   └── src/main/java/...    # controller · service · repository · entity · dto · exception
└── transaction-service/
    └── src/main/java/...
```

## Roadmap

- [x] Repository, README, and design
- [ ] **card-service**: entity, repository, CRUD endpoints, PostgreSQL via Docker
- [ ] card-service: DTOs, validation, global exception handling, Flyway migrations
- [ ] **transaction-service**: calls card-service via RestClient
- [ ] Idempotency-Key handling
- [ ] Optimistic locking on the available limit
- [ ] Resilience4j: timeout, retry, circuit breaker
- [ ] Swagger UI for both services
- [ ] Unit tests (JUnit 5 + Mockito) and controller tests (`@WebMvcTest`)
- [ ] `docker compose up` runs the full stack
- [ ] Stretch: Kafka events + rewards-service, Redis cache, JWT security

## Running locally

> Available once the first service is built.

```bash
# start PostgreSQL
docker compose up -d

# run the services
./gradlew :card-service:bootRun
./gradlew :transaction-service:bootRun

# Swagger UI
# http://localhost:8081/swagger-ui.html
# http://localhost:8082/swagger-ui.html
```

## Author

**Pabitra Kumar Patra**: Java backend developer (Spring Boot, microservices, GCP)
[LinkedIn](https://www.linkedin.com/in/pabitra-patra/) · [GitHub](https://github.com/Pabitrapatra369)
