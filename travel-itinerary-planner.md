# Travel Itinerary Planner and Booking Assistant

A trip-planning workspace for researching destinations, assembling day-by-day itineraries, coordinating travelers, and tracking reservations.

## Goals

- Turn travel research into an organized, shareable itinerary.
- Keep reservations, plans, documents, budgets, and reminders together.
- Adapt plans to dates, locations, interests, mobility needs, and weather.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Cache:** Redis for search results, sessions, and itinerary drafts
- **Integrations:** Maps, flights, lodging, activities, and weather providers behind abstractions

## Core Features

1. Trip creation with destinations, dates, travelers, and preferences.
2. Day-by-day itinerary with activities, locations, notes, and travel time.
3. Reservation import from email, confirmation number, or manual entry.
4. Map view, route ordering, opening hours, and local-time conversion.
5. Shared editing, comments, invitations, and change notifications.
6. Budget tracking across currencies with planned and actual costs.
7. Offline access to itineraries, reservations, emergency contacts, and documents.
8. Weather, disruption, cancellation, and deadline reminders.

## Suggested API

- `POST /api/trips`
- `GET /api/trips/{id}`
- `POST /api/trips/{id}/days/{date}/activities`
- `POST /api/trips/{id}/reservations`
- `POST /api/trips/{id}/members/invite`
- `GET /api/trips/{id}/map`
- `GET /api/trips/{id}/budget`
- `POST /api/imports/reservation`
- `GET /health`

## API Design Notes

- Add `POST /api/trips/{id}/destinations`, `POST /api/trips/{id}/itinerary-items`, `POST /api/trips/{id}/reservations`, and `POST /api/trips/{id}/share`.
- Return local time zone and provider freshness with route, weather, and reservation data.
- Use idempotency keys for imports and protect documents, expenses, and member-management routes by trip role.

## SQL Server Model

- `Trips(Id, OwnerId, Name, StartDate, EndDate, HomeCurrency, CreatedAt)`
- `Destinations(Id, TripId, Name, Country, TimeZone, ArrivalDate, DepartureDate)`
- `ItineraryItems(Id, TripId, DestinationId, StartsAt, EndsAt, Title, Location, Status)`
- `Reservations(Id, TripId, Type, Provider, ConfirmationCode, StartsAt, EndsAt, DetailsJson)`
- `TripMembers(Id, TripId, UserId, Role, JoinedAt)`
- `Expenses(Id, TripId, Category, Amount, Currency, PaidByUserId, CreatedAt)`
- `TripDocuments(Id, TripId, StorageKey, DocumentType, ExpiresAt)`
- `TripEvents(Id, TripId, ActorId, EventType, PayloadJson, CreatedAt)`

## Data Model Notes

- Store local timestamps with an IANA time-zone identifier and preserve the provider’s original reservation data.
- Keep itinerary items and external reservations separate so provider refreshes cannot overwrite user-authored plans.
- Use trip-member roles for documents, expenses, and edits; soft-delete imported records when a provider withdraws them.

## Security and Reliability

- Encrypt stored travel documents and restrict them to trip members.
- Treat provider responses as untrusted input and validate booking identifiers.
- Keep external API keys on the server and apply provider quotas and retries.
- Store times with explicit time zones and preserve the original local time.
- Avoid exposing passport, payment, or reservation data in logs.

## Implementation Details

- Store local times with IANA time zones and preserve provider-originated reservation timestamps.
- Cache external searches with freshness metadata while keeping saved itinerary data independent of providers.
- Recalculate routes and budgets asynchronously without overwriting user-authored plans.

## MVP Plan

Build manual trip planning, destinations, activities, reservations, and expenses before live booking. Treat maps and weather as optional enrichments so saved plans remain useful when providers fail.

The MVP is complete when travelers can create a day-by-day plan, share it, calculate a budget, and view reservation details offline or during an integration outage.

1. Build trips, destinations, itinerary items, reservations, and manual expense tracking.
2. Add map and routing integration with caching and provider fallbacks.
3. Add invitations, shared editing, reminders, and document uploads.
4. Add reservation import, offline synchronization, currency conversion, and tests.

## Important Test Cases

- Test daylight-saving transitions, midnight crossings, provider timeouts, overlapping activities, and currency rounding.
- Verify imports, offline edits, shared roles, and route recalculation do not overwrite plans.

- Test daylight-saving transitions, midnight crossings, overlapping activities, and provider outages.
- Verify failed imports do not overwrite manual plans and shared edits respect trip roles.

- Itinerary times remain correct across daylight-saving and time-zone changes.
- Overlapping activities and impossible travel times are flagged clearly.
- Trip members receive only the permissions granted to their role.
- Provider failures do not delete saved itinerary data.
- Currency conversion records the rate and date used for each calculated total.

## Future Extensions

- Live flight and hotel booking, collaborative conflict resolution, packing lists, accessibility-aware routing, travel insurance, and personalized recommendations.
