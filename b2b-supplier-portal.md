# B2B Supplier Portal

A procurement workspace connecting buyers and suppliers for catalogs, purchase orders, fulfillment, invoices, and collaboration.

## Core Features

- Supplier onboarding, compliance documents, contacts, and capabilities.
- Product catalogs, pricing, lead times, minimums, and inventory availability.
- RFQs, purchase orders, confirmations, shipments, and invoice matching.
- Messages, performance scorecards, disputes, and audit history.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Integration:** Background workers and signed webhook or EDI adapters
- **Cache:** Redis for catalogs and workflow state

## Implementation Details

- Version catalogs and purchase orders so later supplier changes cannot rewrite procurement history.
- Process confirmations, shipments, and invoices idempotently through integration adapters.
- Enforce organization boundaries across search, exports, documents, and supplier-facing workflows.

## MVP Plan

Focus on supplier onboarding, catalogs, RFQs, purchase orders, and confirmations. Defer EDI breadth, automated scoring, and complex invoice matching until order revisions and organization boundaries are reliable.

The MVP is complete when a buyer and supplier can complete one auditable order lifecycle without duplicate messages or cross-tenant access.

1. Build supplier profiles, catalogs, RFQs, and purchase orders.
2. Add confirmations, shipment updates, invoices, and three-way matching.
3. Add approvals, scorecards, integrations, and tests.

## Important Tests

- Test partial orders, catalog revisions, invalid supplier states, and duplicate integration messages.
- Verify every buyer and supplier action is isolated by organization and recorded in revision history.

- Supplier users access only their organization’s records.
- Purchase-order changes require authorization and preserve revision history.
- Duplicate integration messages do not duplicate orders or invoices.
