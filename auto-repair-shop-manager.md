# Auto Repair Shop Manager

A service-management system for repair shops to schedule work, manage inspections, parts, estimates, and customer communication.

## Core Features

- Customers, vehicles, service histories, appointments, and technician assignments.
- Digital inspections with photos, recommendations, and customer approvals.
- Estimates, work orders, parts, labor, invoices, and payment status.
- Service reminders, warranty tracking, inventory, and performance reports.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Storage:** Object storage for inspection images
- **Notifications:** Email and SMS providers

## Suggested API

- `POST /api/customers`
- `POST /api/vehicles`
- `POST /api/appointments`
- `POST /api/appointments/{id}/check-in`
- `POST /api/vehicles/{id}/inspections`
- `POST /api/work-orders`
- `POST /api/work-orders/{id}/approve`
- `POST /api/work-orders/{id}/complete`
- `GET /api/vehicles/{id}/service-history`

Require customer approval for estimate-changing actions and expose work-order totals from server-calculated line items.

## Suggested Data Model

- `Customers(Id, Name, Email, Phone, CreatedAt)`
- `Vehicles(Id, CustomerId, Vin, LicensePlate, Make, Model, Year, Odometer)`
- `Appointments(Id, VehicleId, AdvisorId, StartsAt, EndsAt, Status, Notes)`
- `Inspections(Id, AppointmentId, TechnicianId, Status, CompletedAt)`
- `InspectionFindings(Id, InspectionId, Code, Description, Severity, PhotoKey, Recommendation)`
- `WorkOrders(Id, VehicleId, AppointmentId, Status, ApprovedAt, CompletedAt)`
- `WorkOrderLines(Id, WorkOrderId, LineType, Description, Quantity, UnitPrice, TaxRate)`
- `Invoices(Id, WorkOrderId, TotalAmount, Status, PaidAt)`

Treat the VIN as a natural lookup key but use internal IDs for relationships; preserve approved estimates as revisions.

## Implementation Details

- Keep inspection findings, approved recommendations, work orders, and invoices as distinct states.
- Store labor, parts, taxes, and discounts as line items so totals can be recalculated and audited.
- Protect vehicle histories and uploaded photos with customer and staff authorization checks.

## MVP Plan

Deliver customers, vehicles, appointments, inspections, work orders, and estimates first. Defer parts integrations, advanced scheduling, and predictive maintenance until approval and invoice totals are reliable.

The MVP is complete when a shop can move a vehicle from appointment through approved work order and customer-visible completion history.

1. Build customers, vehicles, appointments, inspections, and work orders.
2. Add estimates, approvals, parts, invoices, and reminders.
3. Add inventory, reporting, integrations, and tests.

## Important Tests

- Test estimate edits, rejected recommendations, partial repairs, and tax or discount boundary values.
- Verify repeated parts, payment, and notification events do not duplicate work or charges.

- Approved estimates cannot change without a new customer approval.
- Work-order totals use consistent labor, tax, and part calculations.
- Vehicle history is visible only to authorized shop staff and the owner.
