# Weather Risk Alert System

A location-aware service that monitors weather hazards and sends targeted alerts to people, teams, and assets.

## Core Features

- Saved locations, monitored routes, thresholds, and alert preferences.
- Severe-weather ingestion, normalization, deduplication, and severity levels.
- Email, SMS, push, and webhook notifications with escalation rules.
- Alert history, acknowledgements, maps, and operational dashboards.

## Tech Stack

- **Backend:** C# with ASP.NET Core and background workers
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server with spatial support
- **Fast state:** Redis for provider caches and alert deduplication

## Suggested API

- `POST /api/monitored-locations`
- `POST /api/alert-policies`
- `GET /api/weather/current?locationId={locationId}`
- `GET /api/warnings?locationId={locationId}&activeAt={timestamp}`
- `GET /api/warnings/{id}`
- `POST /api/alerts/{id}/acknowledge`
- `POST /api/webhooks/weather-provider`
- `GET /api/alert-deliveries/{id}`
- `GET /api/health/provider-status`

Return warning validity, source freshness, and delivery status so clients can distinguish no warning from unavailable data.

## Suggested Data Model

- `Users(Id, Email, TimeZone, Status, CreatedAt)`
- `MonitoredLocations(Id, UserId, Name, Latitude, Longitude, Geometry, Status)`
- `AlertPolicies(Id, UserId, LocationId, HazardType, SeverityThreshold, Channels, Status)`
- `WeatherSources(Id, ProviderName, Status, LastSuccessfulSyncAt)`
- `Warnings(Id, SourceId, ExternalId, HazardType, Severity, ValidFrom, ValidTo, Geometry, Version)`
- `WarningRevisions(Id, WarningId, PayloadHash, ChangeType, ReceivedAt)`
- `AlertDeliveries(Id, WarningId, PolicyId, Channel, Status, SentAt, AcknowledgedAt)`
- `ProviderEvents(Id, SourceId, ExternalEventId, PayloadHash, ProcessedAt)`

Use source event IDs and warning revisions to make updates, cancellations, and notification retries idempotent.

## Implementation Details

- Normalize provider warnings into stable hazard, area, severity, and validity fields.
- Deduplicate alerts by source event and area while preserving revisions and cancellations.
- Show provider freshness and delivery status so users can distinguish silence from healthy conditions.

## MVP Plan

Start with one weather provider, saved locations, severity thresholds, and email alerts. Defer route forecasting, multi-provider consensus, and advanced escalation until warning freshness is visible.

The MVP is complete when a user receives one timely alert per warning, can acknowledge it, and can inspect why it was sent.

1. Integrate one reliable weather provider and normalize warnings.
2. Add locations, thresholds, subscriptions, and notifications.
3. Add route monitoring, acknowledgements, dashboards, and tests.

## Important Tests

- Test warning revisions, cancellations, stale feeds, overlapping areas, and threshold boundaries.
- Verify notification retries do not send duplicate alerts and acknowledgements survive provider outages.

- Duplicate provider warnings do not send duplicate alerts.
- Alerts use the correct location, time zone, and severity threshold.
- Provider outages preserve the last known warning state and surface freshness.
