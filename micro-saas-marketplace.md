# Micro SaaS Marketplace

A marketplace where independent creators publish, price, distribute, and support small software products.

## Core Features

- Creator onboarding, product listings, plans, trials, and subscriptions.
- Search, categories, reviews, demos, and customer purchases.
- Tenant provisioning, license status, usage metering, and webhooks.
- Billing events, refunds, support contacts, and creator analytics.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Billing:** Payment provider behind a webhook abstraction
- **Jobs:** Redis-backed background workers

## Suggested API

- `GET /api/products?query={query}`
- `POST /api/creators/products`
- `POST /api/products/{id}/plans`
- `POST /api/products/{id}/checkout`
- `GET /api/subscriptions/{id}`
- `POST /api/subscriptions/{id}/cancel`
- `GET /api/entitlements/me`
- `POST /api/webhooks/billing-provider`
- `GET /api/creators/me/analytics`
- `POST /api/tenant-instances/{id}/provision`

Separate public catalog routes from creator administration and make subscription, entitlement, and provisioning status independently observable.

## Suggested Data Model

- `Creators(Id, UserId, DisplayName, PayoutStatus, CreatedAt)`
- `Products(Id, CreatorId, Name, Slug, Description, Status)`
- `Plans(Id, ProductId, Name, PriceAmount, Currency, BillingInterval, TrialDays, Status)`
- `Customers(Id, UserId, Email, CreatedAt)`
- `Subscriptions(Id, CustomerId, PlanId, ProviderReference, Status, CurrentPeriodEnd)`
- `Entitlements(Id, CustomerId, ProductId, SubscriptionId, Status, GrantedAt, RevokedAt)`
- `TenantInstances(Id, ProductId, CustomerId, ProvisioningStatus, ExternalKey, CreatedAt)`
- `BillingEvents(Id, ProviderEventId, SubscriptionId, EventType, PayloadHash, ProcessedAt)`
- `Reviews(Id, ProductId, CustomerId, Rating, Body, Status, CreatedAt)`

Separate billing state from product entitlements and make provider event IDs unique for replay-safe reconciliation.

## Implementation Details

- Separate catalog, subscription, entitlement, and tenant-provisioning states.
- Process billing webhooks idempotently and reconcile delayed provider events.
- Keep creator analytics and customer records tenant-scoped with export and deletion workflows.

## MVP Plan

Launch with creator onboarding, a catalog, one subscription plan, checkout, and entitlement provisioning. Defer payouts, usage billing, reviews, and complex tenant isolation until billing reconciliation is proven.

The MVP is complete when a purchase creates the correct entitlement, a failed payment removes access according to policy, and both parties can view their own records.

1. Build creator, product, plan, and marketplace catalog workflows.
2. Add checkout, subscription webhooks, licensing, and tenant provisioning.
3. Add reviews, payouts, moderation, and integration tests.

## Important Tests

- Test trials, upgrades, downgrades, failed payments, refunds, and delayed entitlement events.
- Verify webhook retries cannot provision duplicate tenants or expose creator customer data.

- Webhooks are authenticated, idempotent, and replay-safe.
- Access ends according to the actual subscription state, not a client claim.
- Creators cannot access another creator's customer or revenue data.
