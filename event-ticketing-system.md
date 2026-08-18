# Event Ticketing System

A platform for creating events, selling reserved or general-admission tickets, processing payments, and validating entry.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for seat holds, inventory counters, queues, and rate limits
- **Contracts:** JSON
- **Payments:** Provider SDK behind a payment abstraction

## Core Features

1. Organizer event, venue, schedule, and ticket-type management.
2. General admission and reserved seating with seat maps.
3. Search, checkout, discount codes, taxes, and fees.
4. Temporary seat holds with countdown timers.
5. Payment webhooks, refunds, transfers, and order receipts.
6. QR or barcode ticket generation and scanning.
7. Attendee lists, check-in, cancellations, and reporting.

## Suggested API

- `GET /api/events`
- `GET /api/events/{id}/availability`
- `POST /api/events/{id}/holds`
- `POST /api/orders`
- `POST /api/payments/webhook`
- `GET /api/tickets/{code}`
- `POST /api/check-in`
- `GET /api/organizer/events/{id}/sales`

## API Design Notes

- Add `GET /api/events/{id}/availability`, `POST /api/orders`, `POST /api/orders/{id}/cancel`, and `POST /api/tickets/{code}/verify`.
- Return reservation-hold expiry and require an idempotency key for order creation and payment confirmation.
- Separate organizer reporting scopes from attendee ticket and check-in scopes.

## SQL Server Model

- `Events(Id, OrganizerId, VenueId, Name, StartsAt, EndsAt, Status)`
- `TicketTypes(Id, EventId, Name, Price, Capacity, SoldCount)`
- `Seats(Id, VenueId, Section, RowName, SeatNumber)`
- `SeatInventory(EventId, SeatId, Status, OrderId)`
- `Orders(Id, UserId, EventId, Status, TotalAmount, Currency, CreatedAt)`
- `OrderItems(Id, OrderId, TicketTypeId, SeatId, UnitPrice)`
- `Tickets(Id, OrderItemId, PublicCode, Status, CheckedInAt)`
- `Payments(Id, OrderId, ProviderReference, Status, Amount)`

## Data Model Notes

- Enforce unique `(EventId, SeatId)` inventory rows and allow only one active hold or sold state at a time.
- Store ticket public codes as unique hashes or signed identifiers rather than predictable database IDs.
- Keep payment, ticket, check-in, and refund events auditable so a revoked ticket remains explainable.

## Redis Usage

- `event:hold:{eventId}:{seatId}` with an expiry for temporary reservations.
- Atomic counters for general-admission inventory.
- Checkout idempotency keys and provider rate limits.
- Queue email, ticket generation, and refund jobs.

## Implementation Details

- Use short-lived reservation holds and transactional inventory updates to prevent overselling.
- Make payment and ticket-delivery webhooks idempotent and auditable.
- Issue signed tickets with a revocation path for refunds and event changes.

## MVP Plan

Support one event organizer, one seating model, and a simple ticket type first. Prove inventory holds, checkout, scanning, and refunds before adding reserved seating, transfers, or multi-event packages.

The MVP is complete when a ticket can be purchased once, delivered, scanned, refunded, and rejected after revocation.

1. Build event and ticket-type administration.
2. Add public event discovery and availability.
3. Implement inventory holds and checkout totals.
4. Integrate payments and idempotent webhooks.
5. Generate tickets and add scanner/check-in screens.
6. Test concurrent purchases, expired holds, refunds, and duplicate scans.

## Important Test Cases

- Test simultaneous purchases, expired holds, partial refunds, duplicate scans, and event cancellation.
- Verify inventory, payment, delivery, and revocation remain consistent after retries.

- Two customers cannot purchase the same seat.
- An expired hold returns inventory automatically.
- A payment retry creates one order and one ticket set.
- A ticket can be checked in only once unless an authorized reversal occurs.

## Future Extensions

- Multi-day passes, resale controls, waitlists, venue maps, subscriptions, and organizer settlement reports.
