# Project 03 — Enterprise Backend Capstone

**Level:** advanced  
**Suggested weeks:** 17–24

## Objective

Design and implement a production-minded backend. Choose a bounded domain (for example, appointment scheduling using fictional data, or a logistics workflow). Focus on correctness, maintainability, security, observability, and operations—not technology count.

## Deliverables

1. Requirements and non-functional requirements.
2. Context and component diagrams.
3. Architecture Decision Records (ADRs).
4. Domain model and state transitions.
5. REST API contract (OpenAPI).
6. Database schema and migration strategy.
7. Authentication and resource-level authorization.
8. Unit, integration, and contract tests.
9. Async workflow only where justified.
10. Dockerized development environment.
11. CI pipeline for build, tests, dependency/security checks.
12. Logs, metrics, health checks, and trace context.
13. Deployment guide, rollback plan, and runbook.
14. Load-test plan and bottleneck analysis.
15. Security and data-protection review.

## Architecture path

Start as a modular monolith. Identify module boundaries and failure modes. Introduce messaging or separate services only when independent scaling, ownership, deployment, or reliability requirements justify their complexity.

## Suggested stack

Java + Spring Boot, Spring MVC, Spring Data JPA, Spring Security, PostgreSQL, Redis for a justified cache/session/coordination use case, Kafka or another broker when warranted, JUnit 5, Mockito, Testcontainers, Docker, CI/CD, and OpenTelemetry-compatible observability.

Pin compatible dependency versions using official Spring Boot compatibility documentation; do not blindly follow old tutorial versions.

## Final review

- What are the most important consistency boundaries?
- How are duplicate requests handled?
- What happens when database or broker is unavailable?
- How are secrets and personal data protected?
- Which metrics alert on user-visible failure?
- How can the system be deployed and rolled back safely?
- What changes at 10x load, and why?
