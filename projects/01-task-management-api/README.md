# Project 01 — Task Management API

**Level:** beginner to early intermediate  
**Suggested weeks:** 6–12

## Product scope

Build a REST API for personal task management. A task has an identifier, title, optional description, status, priority, due date, and created/updated timestamps.

## Milestones

### M1 — Domain model
- Define Task and TaskStatus.
- Specify valid status transitions.
- Define validation rules and error cases.
- Write unit tests for domain behavior.

### M2 — HTTP contract

| Method | Path | Purpose |
|---|---|---|
| POST | /api/v1/tasks | Create a task |
| GET | /api/v1/tasks/{id} | Get one task |
| GET | /api/v1/tasks | List with pagination/filtering |
| PATCH | /api/v1/tasks/{id} | Update selected fields |
| DELETE | /api/v1/tasks/{id} | Delete a task |

Document DTOs, status codes, validation, and error format.

### M3 — Persistence
- PostgreSQL schema with constraints.
- JPA entity and repository.
- Database migration scripts.
- Pagination and sorting.
- Transaction boundaries.
- Persistence integration tests.

### M4 — Application quality
- Service layer and centralized exception handling.
- Input validation.
- OpenAPI documentation.
- Unit and integration tests.
- Structured logs without secrets.

### M5 — Security and delivery
- Add user identity and task ownership.
- Ensure users cannot access another user's tasks.
- Add authentication after defining the threat model and API contract.
- Docker Compose for API and database.
- Document configuration and local startup.

## Acceptance criteria

- Invalid requests return stable, useful errors.
- List endpoint supports pagination and filtering.
- Data survives application restart.
- Authorization is enforced at resource level.
- Automated tests cover behavior and access boundaries.
- A new developer can run the service from the README.
