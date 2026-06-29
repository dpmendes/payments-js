# Next.js Code Quality Definition

## Purpose
This document defines the minimum engineering standard for code written in this project. Its goal is to keep the application maintainable, secure, testable, and consistent as it grows.

## Core Principles
- Prefer simple, readable solutions over clever ones.
- Write code that is easy to test and easy to reason about.
- Keep business logic separate from UI concerns.
- Favor secure defaults and avoid handling sensitive payment data directly in the frontend.
- Make the codebase easy to extend for additional payment providers later.

## Frontend Standards
- Use Next.js App Router conventions for routing and layout.
- Keep components small, focused, and reusable.
- Use TypeScript for all new code.
- Prefer server components for data fetching when appropriate, and keep client components minimal.
- Avoid large inline logic inside pages; move reusable logic into hooks, services, or utilities.
- Use descriptive names for variables, functions, and components.
- Keep styles consistent and use a single styling approach across the app.

## Backend and API Standards
- Use a clear separation between controllers, services, repositories, and domain models.
- Validate request input at the boundary.
- Handle errors consistently and return meaningful responses.
- Keep provider-specific payment logic behind an abstraction layer.
- Never store PAN or other card secrets in the application database.

## Security Requirements
- Never collect or store full card numbers directly in the app.
- Use hosted checkout or tokenized fields for payment input.
- Use strong password hashing for user credentials.
- Protect server-side routes and payment operations with proper authentication and authorization.
- Validate webhook signatures and make webhook processing idempotent.

## Testing Expectations
- Write unit tests for business logic and utility functions.
- Write integration tests for API routes and payment-related flows where practical.
- Prefer real behavior over mock-heavy tests.
- Ensure critical flows such as authentication and payment status updates are covered.

## Quality Bar
Before merging code, confirm that:
- TypeScript builds without errors.
- Linting passes.
- Relevant tests pass.
- Sensitive data is never stored or logged inappropriately.
- The change is consistent with the architecture and this definition.

## Review Expectations
- Pull requests should be easy to review and explain.
- Changes should be scoped to a single concern when possible.
- New code should not introduce unnecessary complexity.
- Documentation should be updated when behavior or architecture changes.
