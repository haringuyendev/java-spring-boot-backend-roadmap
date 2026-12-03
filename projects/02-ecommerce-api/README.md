# Project 02 — E-commerce Backend

**Level:** intermediate  
**Suggested weeks:** 13–18

## Scope

Build a modular commerce backend for catalog, cart, orders, inventory, and payment-provider integration boundaries. Start with a modular monolith; do not split into microservices before a demonstrated need.

## Suggested modules

- Catalog: products, categories, prices, availability.
- Cart: user cart and cart items.
- Order: lifecycle and immutable order-line snapshots.
- Inventory: stock reservations and release.
- Payment: provider abstraction, payment intents, webhook processing.
- Identity: authenticated user and role model.

## Engineering requirements

- Use transactions for state changes that must be atomic.
- Prevent overselling with an explicit concurrency strategy.
- Use idempotency keys for retryable order/payment operations.
- Treat provider callbacks as untrusted input; verify signatures according to provider documentation.
- Do not store card security codes or raw payment credentials.
- Record audit-relevant state transitions.
- Enforce authorization and ownership on user-scoped resources.
- Use an outbox pattern when asynchronous delivery justifies it.

## Milestones

1. Domain model and state diagrams.
2. Relational schema and migrations.
3. REST contracts and validation.
4. Cart and checkout transaction.
5. Inventory concurrency tests.
6. Payment adapter and fake local provider.
7. Webhook verification and idempotent processing.
8. Integration tests and observability.
9. Containerized environment and operational runbook.

## Acceptance criteria

- Duplicate requests do not create duplicate orders or payments.
- Failed checkout leaves no partially committed order state.
- Concurrent checkout cannot silently oversell inventory.
- Users can only read their own carts and orders.
- Payment secrets are externalized and never committed.
- Tests cover retries, duplicate callbacks, and failure paths.
