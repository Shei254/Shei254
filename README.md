## Eric Chege

**Senior full-stack engineer**: Java / Spring Boot · React / Next.js · PostgreSQL · distributed systems
Nairobi, Kenya (UTC+3) · open to remote contract and full-time roles · [chegeeric66@gmail.com](mailto:chegeeric66@gmail.com)

I design and ship SaaS products end to end: the domain model, APIs, data layer, security, front end, and the infrastructure underneath. Recent projects include multi-tenant compliance software, an event-sourced lending system, a Kafka-based ride-hailing backend, and a paid browser extension. I work with clients in the US, Europe and Kenya.

### Recent work

Most of it is private client code. I'm happy to walk through the code, architecture decisions and tests on a call.

| Project | Highlights |
|---|---|
| **Compliance platform for US childcare centers** | Spring Boot 4 / Java 25 and React 19. Tenant isolation enforced by PostgreSQL row-level security, Keycloak onboarding, OpenAPI-generated client types, and Playwright tests with axe accessibility checks. |
| **Wheelchair-accessible ride-hailing (Boston)** | Five event-driven services on Kafka with Avro contracts and a transactional outbox. Road-network driver ranking on a self-hosted Valhalla router, H3 geospatial indexing, and an Expo driver app. |
| **Loan management for a Kenyan group lender** | Axon event sourcing and CQRS on a PostgreSQL event store, plus a custom event-upcasting layer. OpenFGA resource authorization and PII encrypted at rest under Kenya's Data Protection Act. |
| **Multi-tenant daycare SaaS** | Reactive Spring WebFlux / R2DBC microservices behind a Spring Cloud Gateway BFF, a custom Keycloak SPI feeding RabbitMQ sagas, and K3s on Oracle Cloud with Helmfile. |
| **[AdBump](https://github.com/Shei254/adbump)** (my own product) | Chrome MV3 extension with a Spring Boot API: OAuth PKCE from the service worker, quota gating that fails closed, and Stripe subscriptions. |

### Public projects

- [**mit-6.5840-distributed-systems**](https://github.com/Shei254/mit-6.5840-distributed-systems): Raft consensus with snapshots, a linearizable key-value server and MapReduce, in Go.
- [**laravel-aws-marketplace**](https://github.com/Shei254/laravel-aws-marketplace): a Laravel package for AWS Marketplace SaaS fulfillment (customer resolution and entitlements).
- [**c-networking-toolkit**](https://github.com/Shei254/c-networking-toolkit): an HTTPS web scraper, HTTP client and DNS tools written from scratch in C.
- [**asio-load-balancer**](https://github.com/Shei254/asio-load-balancer): a round-robin HTTP load balancer in C++17 on Boost.Asio.
- [**catalog-service**](https://github.com/Shei254/catalog-service): a Spring Boot 3 service with Testcontainers tests and a CI pipeline with vulnerability scanning.

### Tech

**Backend:** Java, Spring Boot, Spring WebFlux, Spring Modulith, Axon Framework, Go, Node.js, PHP / Laravel
**Frontend:** TypeScript, React, Next.js, Vite, Tailwind CSS, Chrome extensions (MV3), Expo / React Native
**Data and messaging:** PostgreSQL, R2DBC, Kafka, RabbitMQ, Redis, DynamoDB
**Security:** Keycloak (OIDC, PKCE, SPIs), OpenFGA, multi-tenancy and row-level security
**Infrastructure:** Docker, Kubernetes (K3s), Helmfile, Oracle Cloud, AWS, GitHub Actions
**Testing:** JUnit 5, Testcontainers, Vitest, Playwright

### How I work

Decisions written down as ADRs, a shared domain glossary, tests at every layer, and CI on every change.
