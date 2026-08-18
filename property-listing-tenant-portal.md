# Property Listing and Tenant Portal

A property-management workspace for listing units, handling applications, collecting rent, and managing tenant requests.

## Core Features

- Properties, units, listings, amenities, availability, and media.
- Applications, screening workflows, leases, residents, and documents.
- Maintenance requests, vendor assignments, messages, and status updates.
- Rent charges, payments, receipts, notices, inspections, and reports.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Storage:** Object storage for leases and images
- **Payments:** External provider with webhook handling

## Suggested API

- `GET /api/listings?location={location}&status={status}`
- `POST /api/properties/{id}/listings`
- `POST /api/listings/{id}/inquiries`
- `POST /api/units/{id}/applications`
- `POST /api/applications/{id}/decision`
- `POST /api/leases`
- `POST /api/maintenance-requests`
- `PATCH /api/maintenance-requests/{id}`
- `POST /api/webhooks/payment-provider`
- `GET /api/leases/{id}/documents`

Apply distinct permissions for applicants, tenants, managers, owners, and vendors; do not expose screening or lease documents through public listing routes.

## Suggested Data Model

- `Properties(Id, OwnerOrganizationId, Name, Address, Status)`
- `Units(Id, PropertyId, UnitNumber, Bedrooms, RentAmount, Status)`
- `Listings(Id, UnitId, Title, Description, PublishedAt, UnpublishedAt, Status)`
- `Applicants(Id, Name, Email, Status, CreatedAt)`
- `Applications(Id, UnitId, ApplicantId, Status, SubmittedAt, DecidedAt)`
- `Leases(Id, UnitId, PrimaryTenantId, StartsOn, EndsOn, RentAmount, Status)`
- `MaintenanceRequests(Id, UnitId, TenantId, Priority, Description, Status, CreatedAt)`
- `Payments(Id, LeaseId, ProviderReference, Amount, DueOn, Status, PaidAt)`
- `Documents(Id, PropertyId, UnitId, LeaseId, StorageKey, DocumentType, ExpiresAt)`

Model unit availability from leases and application holds, and apply separate permissions to tenant, manager, vendor, and owner records.

## Implementation Details

- Separate listing availability from approved lease occupancy and temporary application holds.
- Reconcile payment webhooks by provider event ID and retain receipts independent of provider dashboards.
- Keep leases, screening artifacts, maintenance details, and messages under distinct access policies.

## MVP Plan

Start with listings, inquiries, applications, leases, maintenance requests, and tenant messaging. Defer screening providers and rent payments until document permissions and unit availability are correct.

The MVP is complete when a manager can place a tenant in a unit, the tenant can report an issue, and both see only their authorized records.

1. Add properties, listings, inquiries, applications, and tenant accounts.
2. Implement leases, maintenance tickets, payments, and notifications.
3. Add vendor access, inspections, reporting, and tests.

## Important Tests

- Test competing applications, lease date boundaries, partial payments, and maintenance reassignment.
- Verify payment retries and document exports preserve tenant, manager, and vendor boundaries.

- Tenants can see only their own lease, payment, and maintenance data.
- Payment webhooks are idempotent and reconcile failed transactions.
- Listing availability reflects approved leases and reservation holds.
