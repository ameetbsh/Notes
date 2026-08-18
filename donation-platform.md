# Donation Platform

A fundraising platform for nonprofits and campaigns to collect donations, communicate impact, and manage recurring support.

## Core Features

- Organization profiles, campaigns, goals, stories, and updates.
- One-time and recurring donations with receipts and donor preferences.
- Peer-to-peer fundraising pages, matching gifts, and referral tracking.
- Refunds, fraud review, exports, tax statements, and campaign analytics.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Payments:** Provider abstraction with signed webhooks
- **Jobs:** Redis-backed receipt and reconciliation workers

## Suggested API

- `GET /api/campaigns`
- `POST /api/campaigns`
- `POST /api/campaigns/{id}/donations`
- `GET /api/donations/{id}`
- `POST /api/donations/{id}/refund`
- `POST /api/campaigns/{id}/fundraising-pages`
- `POST /api/webhooks/payment-provider`
- `GET /api/campaigns/{id}/impact`
- `GET /api/donors/me/receipts`

Return a payment intent before confirming a donation, and make webhook processing the source of final payment and receipt status.

## Suggested Data Model

- `Organizations(Id, Name, RegistrationNumber, Status, CreatedAt)`
- `Campaigns(Id, OrganizationId, Name, GoalAmount, Currency, StartsAt, EndsAt, Status)`
- `Donors(Id, Email, Name, ConsentStatus, CreatedAt)`
- `DonationIntents(Id, CampaignId, DonorId, Amount, Currency, Frequency, Status, ProviderReference)`
- `PaymentEvents(Id, DonationIntentId, ProviderEventId, EventType, PayloadHash, ProcessedAt)`
- `Receipts(Id, DonationIntentId, ReceiptNumber, IssuedAt, StorageKey)`
- `FundraisingPages(Id, CampaignId, OwnerId, Slug, Status)`
- `CampaignAllocations(Id, CampaignId, DonationIntentId, Amount, CreatedAt)`

Use provider event IDs as unique keys and keep donor identity separate from payment-provider details.

## Implementation Details

- Keep donation intent, payment state, receipt state, and campaign allocation separate.
- Authenticate and deduplicate provider webhooks before updating totals or sending receipts.
- Minimize stored donor data and provide clear consent, refund, export, and deletion workflows.

## MVP Plan

Launch with organization profiles, campaigns, one-time donations, receipts, and webhook reconciliation. Defer peer fundraising, matching gifts, and complex grants until payment and donor privacy are stable.

The MVP is complete when a donor can give once, receive a correct receipt, and see the campaign total update exactly once after retries.

1. Build organizations, campaigns, checkout, and donor receipts.
2. Add recurring billing, webhooks, refunds, and reconciliation.
3. Add peer fundraising, moderation, reporting, and tests.

## Important Tests

- Test declined, delayed, refunded, duplicated, and partially allocated donations.
- Verify webhook retries cannot create duplicate receipts, campaign totals, or donor notifications.

- Payment events are authenticated, idempotent, and auditable.
- Donor payment data is never stored beyond the provider token.
- Refunds and failed recurring payments update campaign totals correctly.
