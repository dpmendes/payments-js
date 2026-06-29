# Architecture Overview

## 1. High-Level System Overview

This project is a payments-enabled application built around a trusted external payment provider, with Stripe as the first provider for credit card payments. The application owns customer identity, authentication, and business rules, while the payment provider handles the actual payment execution and sensitive payment operations.

The system is designed around a clean separation of concerns:
- the frontend presents the user experience
- the backend manages application state and business logic
- the payment provider executes payment-related operations
- the database persists application-owned data and payment references

The core architectural goal is to keep the business logic independent from any specific payment provider so additional providers, such as PIX gateways, can be added later without rewriting the application.

## 2. Request Flow for Payments and Webhooks

### User-facing payment flow
1. A user authenticates into the application.
2. The frontend requests a payment session or checkout flow from the backend.
3. The backend creates a payment intent, checkout session, or equivalent request through the selected provider.
4. The provider returns a redirect URL, client secret, or payment reference.
5. The frontend completes the payment flow through the provider-hosted experience.
6. The provider sends a success or failure result back to the application through a redirect callback or direct API confirmation.
7. The backend updates the internal payment record and related business state.

### Webhook flow
1. The provider sends webhook events for payment lifecycle changes such as succeeded, failed, refunded, or disputed.
2. The backend validates the webhook signature and verifies the event payload.
3. The backend checks for idempotency before applying state changes.
4. The backend updates the internal payment record and related domain state.
5. The backend acknowledges the webhook successfully once the event is processed.

## 3. Main Folders and Responsibilities

### apps/web
Responsible for the user interface and client-side experience.
- authentication screens
- account and billing pages
- payment initiation experience
- redirect handling for payment success and cancellation

### apps/api
Responsible for the backend application services.
- authentication and authorization
- business rules for payments and orders
- integration with payment providers
- webhook handling and event processing
- persistence and domain service orchestration

### packages/shared
Responsible for shared contracts and domain types used across the app.
- payment provider interfaces
- shared DTOs and schemas
- domain enums and common types
- reusable validation or serialization helpers

### db
Responsible for persistence definitions.
- PostgreSQL schema and migrations
- seed or setup scripts when needed

### docs or config files
Responsible for operational configuration.
- environment variables
- deployment configuration
- linting, formatting, and testing setup

## 4. Provider Abstraction Pattern

Payment provider integration should be encapsulated behind a stable abstraction so the rest of the application remains provider-agnostic.

### Recommended pattern
- Define a common interface for payment operations such as:
  - createCheckoutSession
  - createPaymentIntent
  - confirmPayment
  - refundPayment
  - syncPaymentStatus
- Implement provider-specific adapters for each gateway.
- Keep provider credentials and low-level SDK usage inside the adapter layer.
- Expose a single service in the application layer that consumes the abstraction.

This keeps the domain logic clean and allows additional providers to be added without changing the business flow code.

## 5. Data Flow and Persistence Boundaries

### Application-owned data
The application database should own data such as:
- users and authentication records
- orders or invoices
- internal payment records
- provider account references
- payment status history
- webhook event receipts

### Provider-owned data
The payment provider owns the actual payment execution state and sensitive payment operations.
- card or bank details handled by the provider
- provider-issued payment identifiers
- provider-managed transaction lifecycle state

### Persistence boundary
The application should store only the minimum provider reference data needed to correlate its internal state with the provider’s state. The application should not attempt to duplicate sensitive payment data that belongs to the provider.

## 6. Security and Operational Concerns

### Security
- Never collect or store PAN directly in the application.
- Prefer hosted checkout or tokenized fields for card entry.
- Hash user passwords with a strong algorithm such as Argon2id or bcrypt.
- Validate all incoming requests and enforce authorization on protected routes.
- Use idempotency keys to prevent duplicate payment creation requests.
- Verify webhook signatures and process events in a replay-safe way.

### Operational concerns
- Log structured events for payments and webhook processing.
- Handle retries and duplicate webhooks safely.
- Keep provider configuration in environment variables and secret stores.
- Track payment state transitions clearly to support reconciliation and debugging.
- Ensure the system can recover from transient failures without creating duplicate payment records.

## 7. Scaling and Future Decomposition

The MVP will be built as a **modular monolith** rather than as microservices. This approach prioritizes simplicity now while preparing the system for future decomposition if scaling demands it.

### Why a modular monolith for MVP
- Payment systems require tight consistency during MVP; early microservices add distributed state complexity that makes this harder.
- You'll discover your real bottlenecks by running at smaller scale first.
- Microservices operational overhead (deployment, monitoring, debugging) is not yet justified.

### Preparing for future extraction
Structure the monolith as if each logical service were separate:

**Clear service boundaries**
- Keep authentication, payments, orders, and webhooks as distinct logical modules with defined interfaces between them.
- Avoid cross-cutting data access; each service should own its tables and repositories.

**Async processing with job queues**
- Use a background job queue (such as Bull or pg-boss) for webhook processing, payment retries, and non-critical updates.
- This pattern works equally well in a monolith and in a future microservice architecture.
- Webhook processing is the most likely first candidate for extraction because it is naturally async and tolerates retries.

**Structured logging and correlation IDs**
- Log all events with a correlation ID that traces a request through the system.
- This provides immediate debugging value and later enables distributed tracing across extracted services.

**Data boundaries**
- Keep tight boundaries around which service owns which data.
- Don't allow the orders service to directly access payment tables, or vice versa.
- Enforce this mentally now; it becomes a hard boundary later.

**API contract thinking**
- Document what each logical service exposes to others (e.g., "payments service provides checkoutSession and webhook listeners").
- Extraction becomes straightforward when contracts are explicit.

### Likely extraction path
If scaling becomes necessary, webhook processing is the natural first candidate because:
- It is inherently async and can tolerate eventual consistency.
- It is isolated from the main request path.
- It has clear failure modes and retry semantics.

The payment provider abstraction ensures that adding a new provider or extracting payment logic later does not require rewriting business rules.

## 8. Recommended MVP Scope

For the initial version, the architecture should prioritize:
- secure authentication owned by the application
- Stripe integration for card payments
- provider abstraction for future extension
- webhook-driven payment state updates
- clear separation between app identity and payment execution
- modular structure that supports future service extraction
