You are tasked with building a payment middleware system that acts as an abstraction layer between external payment providers and internal platform APIs.

## Architecture

Provider (e.g. Flowpay, Mangopay) → Adapter → Middleware Core → Internal Platform APIs

The core principle: internal platform APIs must be completely agnostic to the payment provider in use. They only communicate with the middleware through a stable, versioned contract.

## Project Structure

Build a monorepo with the following packages:

- `packages/core` — the middleware itself: unified API, routing logic, normalized models, webhook handling
- `packages/adapters/flowpay` — Flowpay-specific adapter (https://v2.flowpay.it/)
- `packages/adapters/mangopay` — Mangopay-specific adapter (https://docs.mangopay.com/api-reference/overview/introduction)
- `packages/sdk` — optional client SDK for internal platforms to call the middleware
- `packages/types` — shared TypeScript types and interfaces (contracts)

## Core Responsibilities

The middleware core must:

1. Expose a stable REST API (versioned, e.g. `/v1/wallets`, `/v1/transfers`, `/v1/payments`) consumed by internal platforms
2. Route each request to the correct adapter based on configuration (provider can be set globally or per-tenant/app)
3. Normalize requests and responses between the internal contract and provider-specific formats
4. Receive webhooks from providers, normalize them into standard internal events, and forward them to registered platform endpoints
5. Handle errors uniformly — map provider-specific errors to a standard error schema

## Adapter Responsibilities

Each adapter must implement a common `IPaymentAdapter` interface that includes at minimum:

- Wallet management: create, get, list
- Transfers: initiate, get status
- Payments: create, capture, refund
- KYC: submit documents, get status
- Webhooks: verify signature, parse and normalize event payload

## Contracts (types package)

Define unified TypeScript interfaces for:

- `Wallet`, `Transfer`, `Payment`, `Refund`, `KycDocument`, `KycStatus`
- `WebhookEvent` with a standard `type` enum (e.g. `payment.completed`, `transfer.failed`, `kyc.approved`)
- `AdapterError` with standard error codes
- `IPaymentAdapter` interface that all adapters must implement

## Key Design Principles

- **Provider agnosticism**: internal platforms never import adapter packages directly
- **Extensibility**: adding a new provider = adding a new adapter that implements `IPaymentAdapter`. Zero changes to core or internal platforms.
- **Configuration-driven routing**: which adapter to use is determined by config/env, not by code in the platforms
- **Webhook normalization**: all provider webhooks are translated into the same internal event format before being dispatched
- **Versioned API**: the middleware REST API is versioned so internal platforms are protected from breaking changes

## Tech Stack

- Runtime: Node.js with TypeScript
- Framework: Fastify (for the core REST API)
- Monorepo: pnpm workspaces + Turborepo
- Validation: Zod (for request/response validation and contract enforcement)
- Testing: Vitest with mocked adapters
- HTTP client: got or axios inside adapters

## Deliverables

1. Full monorepo scaffold with all packages
2. `IPaymentAdapter` interface fully defined in `packages/types`
3. Core middleware with routing, normalization, error handling and webhook dispatcher
4. Flowpay adapter implementing `IPaymentAdapter` (use https://v2.flowpay.it/ API docs)
5. Mangopay adapter implementing `IPaymentAdapter` (use https://docs.mangopay.com/api-reference/overview/introduction)
6. README explaining how to add a new adapter in the future
7. At least one integration test per adapter using mocked HTTP responses

## What must NEVER change when swapping providers

- The REST API contract exposed by the middleware to internal platforms
- The TypeScript types in `packages/types`
- Any code inside the internal platform applications

Only thing needed to add/swap a provider: implement a new adapter in `packages/adapters/<provider-name>` and update the configuration.

Please decompose this into small Backlog.md tasks.
