# Parking Space Finder

A location-based service for discovering, reserving, and managing public, private, and event parking spaces.

## Core Features

- Space listings with location, dimensions, pricing, access rules, and photos.
- Search by destination, time, vehicle type, accessibility, and EV charging.
- Reservations, entry instructions, extensions, cancellations, and receipts.
- Host availability, occupancy updates, reviews, disputes, and analytics.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server with spatial queries
- **Cache:** Redis for availability and reservation holds
- **Payments:** External payment provider

## Suggested API

- `GET /api/parking-spaces?near={latitude},{longitude}&from={from}&to={to}`
- `GET /api/parking-spaces/{id}/availability`
- `POST /api/reservation-holds`
- `POST /api/reservations`
- `GET /api/reservations/{id}`
- `POST /api/reservations/{id}/cancel`
- `POST /api/reservations/{id}/extend`
- `GET /api/reservations/{id}/access-instructions`
- `POST /api/webhooks/payment-provider`

Return an expiry for every hold and reservation, and withhold access instructions until payment is confirmed.

## Suggested Data Model

- `Hosts(Id, UserId, DisplayName, Status, CreatedAt)`
- `ParkingSpaces(Id, HostId, Address, Latitude, Longitude, VehicleType, Accessibility, Status)`
- `AvailabilityWindows(Id, ParkingSpaceId, StartsAt, EndsAt, PriceAmount, Currency)`
- `Reservations(Id, ParkingSpaceId, RenterId, StartsAt, EndsAt, HoldExpiresAt, Status, IdempotencyKey)`
- `Payments(Id, ReservationId, ProviderReference, Amount, Currency, Status, CreatedAt)`
- `AccessInstructions(Id, ReservationId, Instructions, AvailableAt, ExpiresAt)`
- `OccupancyEvents(Id, ParkingSpaceId, ReservationId, EventType, OccurredAt)`
- `Reviews(Id, ReservationId, AuthorId, Rating, Body, CreatedAt)`

Prevent overlapping active reservations at the database or transaction boundary and reveal access instructions only after confirmation.

## Implementation Details

- Use expiring reservation holds and transactional availability checks to prevent double booking.
- Keep exact access instructions hidden until a reservation is confirmed.
- Record entry, extension, cancellation, and refund events for host and renter reconciliation.

## MVP Plan

Support listed spaces, map search, availability windows, reservation holds, and simple checkout. Defer sensor integrations, dynamic pricing, and fleet accounts until the reservation state machine is proven.

The MVP is complete when a renter can reserve one space, receive access instructions, cancel within policy, and receive the correct receipt.

1. Add spaces, locations, availability, and map-based search.
2. Implement temporary holds, booking, cancellation, and receipts.
3. Add host tools, occupancy events, reviews, and tests.

## Important Tests

- Test overlapping holds, expired reservations, inaccessible spaces, extensions, and cancellation cutoffs.
- Verify payment retries cannot create duplicate bookings or expose access instructions early.

- Concurrent users cannot reserve the same space and time range.
- Expired holds release inventory reliably.
- Location and access instructions are visible only to authorized renters.
