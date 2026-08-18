# Bike Sharing and Route Planner

A cycling app combining shared-bike availability, safe route planning, trip tracking, and maintenance reporting.

## Core Features

- Station and bike availability with map and route search.
- Routes optimized for bike lanes, elevation, distance, and safety preferences.
- Reservations, unlock sessions, trip history, and pricing estimates.
- User-reported hazards, station issues, maintenance queues, and analytics.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server with spatial support
- **Live state:** Redis and SignalR
- **Maps:** Routing provider abstraction

## Suggested API

- `GET /api/stations?near={latitude},{longitude}`
- `GET /api/bikes/availability`
- `POST /api/routes/preview`
- `POST /api/reservations`
- `POST /api/reservations/{id}/cancel`
- `POST /api/rentals`
- `POST /api/rentals/{id}/end`
- `POST /api/stations/{id}/reports`

Include feed freshness and route-calculation metadata in responses; use idempotency keys for reservation and rental actions.

## Suggested Data Model

- `Stations(Id, ExternalId, Name, Latitude, Longitude, Capacity, Status, FeedUpdatedAt)`
- `Bikes(Id, ExternalId, BikeType, Status, CurrentStationId, LastSeenAt)`
- `Users(Id, Email, Status, CreatedAt)`
- `Routes(Id, UserId, StartPoint, EndPoint, PreferencesJson, DistanceMeters, CreatedAt)`
- `Reservations(Id, UserId, BikeId, StationId, ExpiresAt, Status, IdempotencyKey)`
- `RentalSessions(Id, UserId, BikeId, StartedAt, EndedAt, StartStationId, EndStationId, CostAmount)`
- `StationReports(Id, StationId, UserId, ReportType, Description, Status, CreatedAt)`

Keep provider station identifiers unique and treat feed timestamps as part of availability so stale data cannot appear live.

## Implementation Details

- Mark station feeds with freshness timestamps and avoid presenting stale availability as live.
- Use expiring reservations and idempotency keys for unlock, return, and payment operations.
- Keep route preferences separate from provider map data so saved routes remain usable during outages.

## MVP Plan

Start with station search, route planning, availability, and trip history. Defer unlocking, payment, and live fleet commands until provider freshness and route fallback behavior are proven.

The MVP is complete when a rider can find a usable station, plan a route, and distinguish current availability from stale data.

1. Add station data, bike availability, routes, and trip planning.
2. Implement reservation and rental-session flows.
3. Add reports, maintenance workflows, notifications, and tests.

## Important Tests

- Test stale station feeds, empty routes, inaccessible stations, and unit or time-zone changes.
- Verify reservation, unlock, return, and payment retries remain idempotent.

- A bike or dock cannot be reserved twice during overlapping holds.
- Stale station feeds are clearly marked and do not appear current.
- Route calculations preserve distance units and user safety preferences.
