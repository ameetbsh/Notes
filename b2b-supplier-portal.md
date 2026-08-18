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

## Suggested API

- `POST /api/suppliers`
- `POST /api/suppliers/{id}/catalogs`
- `GET /api/catalogs?query={query}&supplier={supplierId}`
- `POST /api/purchase-requests`
- `POST /api/purchase-orders`
- `POST /api/purchase-orders/{id}/confirm`
- `POST /api/purchase-orders/{id}/shipments`
- `POST /api/purchase-orders/{id}/invoices`
- `POST /api/integrations/{provider}/events`

Scope every route by the caller’s organization and use idempotency keys for order, shipment, invoice, and integration writes.

## Suggested Data Model

- `Organizations(Id, Name, Type, Status, CreatedAt)`
- `OrganizationMembers(Id, OrganizationId, UserId, Role, Status)`
- `SupplierProfiles(Id, OrganizationId, TaxIdentifier, Status, ApprovedAt)`
- `Catalogs(Id, SupplierId, Version, Status, PublishedAt)`
- `CatalogItems(Id, CatalogId, Sku, Name, UnitPrice, Currency, LeadTimeDays, IsActive)`
- `PurchaseRequests(Id, BuyerOrganizationId, Status, CreatedAt)`
- `PurchaseOrders(Id, BuyerOrganizationId, SupplierId, Number, Revision, Status, TotalAmount)`
- `PurchaseOrderLines(Id, PurchaseOrderId, CatalogItemId, Quantity, UnitPrice)`
- `Shipments(Id, PurchaseOrderId, TrackingNumber, Status, ShippedAt, DeliveredAt)`
- `Invoices(Id, PurchaseOrderId, SupplierInvoiceNumber, TotalAmount, Status)`

Scope every business record by organization and keep purchase-order revisions immutable after confirmation.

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
