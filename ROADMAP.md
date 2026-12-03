# Backend Developer Roadmap — Java / Spring Boot

Adapted from the broad [roadmap.sh Backend Developer](https://roadmap.sh/backend) map, with a Java/Spring Boot specialization. This is a skills map, not a fixed promise of employment readiness.

## 1. Programming foundations

- [ ] Java syntax, primitive/reference types, operators, control flow
- [ ] Methods, packages, access modifiers
- [ ] OOP: encapsulation, abstraction, inheritance, polymorphism
- [ ] Interfaces, records, enums, immutability
- [ ] Collections, generics, equals/hashCode, comparator
- [ ] Exceptions and resource management
- [ ] Lambdas, functional interfaces, Stream API, Optional
- [ ] Basic algorithms and complexity

## 2. Java runtime and tooling

- [ ] JDK vs JVM, compilation, bytecode
- [ ] Classpath and module-path basics
- [ ] Heap, stack, garbage-collection concepts
- [ ] Threads, executors, synchronization, concurrent collections
- [ ] Maven lifecycle, dependencies, plugins, profiles
- [ ] Debugger and logging
- [ ] Git branches, commits, merge/rebase

## 3. Backend and web foundations

- [ ] Client/server model and request-response lifecycle
- [ ] DNS, TCP, TLS, ports, proxies
- [ ] HTTP methods, headers, status codes, caching
- [ ] JSON and serialization
- [ ] REST resource modeling, pagination, filtering, sorting
- [ ] Idempotency, retries, timeouts, rate limiting
- [ ] API versioning and backward compatibility
- [ ] OpenAPI documentation

## 4. Data and persistence

- [ ] Relational modeling, normalization, constraints
- [ ] SQL: SELECT, JOIN, GROUP BY, subqueries, CTEs
- [ ] Safe inserts, updates, deletes
- [ ] Transactions, ACID, isolation, locking
- [ ] Indexes, query plans, N+1 problem
- [ ] PostgreSQL development and backup concepts
- [ ] JDBC and connection pools
- [ ] JPA entities, relationships, persistence context
- [ ] Hibernate fetching, cascades, optimistic locking
- [ ] Flyway or Liquibase migrations

## 5. Spring and application architecture

- [ ] Dependency Injection and Inversion of Control
- [ ] ApplicationContext, beans, scopes, lifecycle
- [ ] Configuration properties and profiles
- [ ] Spring MVC request flow
- [ ] Controller/service/repository responsibilities
- [ ] DTO mapping; avoid exposing entities
- [ ] Validation and centralized exception handling
- [ ] Spring Data repositories and custom queries
- [ ] Transactions with @Transactional
- [ ] Layered architecture and modular monolith basics

## 6. Security and quality

- [ ] Authentication vs authorization
- [ ] Password hashing; never store plaintext
- [ ] Spring Security filter chain
- [ ] Session and token authentication trade-offs
- [ ] JWT validation, expiry, rotation/revocation considerations
- [ ] Role- and resource-based access control
- [ ] CORS, CSRF, validation, output encoding
- [ ] OWASP Top 10 awareness
- [ ] Unit, slice, integration, end-to-end tests
- [ ] JUnit 5, Mockito, MockMvc, Testcontainers
- [ ] Structured logs; avoid secrets and sensitive data
- [ ] Metrics, tracing, health checks

## 7. Distributed systems

- [ ] Cache-aside and cache invalidation; Redis fundamentals
- [ ] Async processing and message brokers
- [ ] Kafka topics, partitions, consumer groups, offsets
- [ ] At-least-once delivery, idempotent consumers, retries, DLQ
- [ ] Eventual consistency and distributed transactions
- [ ] Outbox and saga concepts
- [ ] Timeout, retry, circuit breaker, bulkhead
- [ ] Service discovery and API gateway concepts
- [ ] Monolith vs modular monolith vs microservices trade-offs

## 8. Production and operations

- [ ] Linux process, filesystem, permissions, networking
- [ ] Docker images, containers, volumes, networks
- [ ] Docker Compose for local dependencies
- [ ] Environment configuration and secret management
- [ ] CI: compile, test, package, scan
- [ ] Deployment strategies and rollback
- [ ] Logs, metrics, traces
- [ ] Profiling and load-test basics
- [ ] Backup/restore and disaster-recovery concepts
- [ ] Cloud fundamentals and cost awareness

## Definition of done

A topic is not complete merely because it has been read. Mark it complete after you can explain it without notes, implement a small example, test an edge case, and describe one trade-off or failure mode.
