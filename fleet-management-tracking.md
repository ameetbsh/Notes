# Fleet Management and Vehicle Tracking System

A fleet operations platform for monitoring vehicles, dispatching work, tracking maintenance, and improving driver and asset utilization.

## Goals

- Provide live visibility into vehicles, drivers, routes, and delivery work.
- Detect maintenance needs and unsafe operating patterns early.
- Centralize dispatch, fuel, inspections, and fleet reporting.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and background workers
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server with spatial data support
- **Live updates:** Redis and SignalR
- **Maps:** Geocoding and routing provider behind an abstraction

## Core Features

1. Vehicle, driver, equipment, and document management.
2. GPS location ingestion and live fleet map.
3. Trips, assignments, routes, geofences, and arrival events.
4. Driver inspections, defects, maintenance schedules, and work orders.
5. Fuel, mileage, utilization, and operating-cost tracking.
6. Alerts for speeding, idling, geofence violations, and overdue service.
7. Role-based access, audit history, and operational dashboards.

## Suggested API

- `POST /api/vehicles`
- `GET /api/vehicles?status={status}`
- `POST /api/telemetry/locations`
- `POST /api/trips`
- `GET /api/fleet/live`
- `POST /api/vehicles/{id}/inspections`
- `POST /api/maintenance/work-orders`
- `GET /api/reports/utilization`
- `GET /health`

## API Design Notes

- Add `GET /api/vehicles/{id}/location-history`, `GET /api/vehicles/{id}/maintenance`, and `POST /api/geofences`.
- Authenticate telemetry with a device credential and return an ingestion result containing accepted, rejected, and duplicate counts.
- Use cursor pagination for location history and include data freshness in live fleet responses.

## SQL Server Model

- `Vehicles(Id, FleetNumber, Type, Status, Odometer, AssignedDriverId)`
- `Drivers(Id, UserId, LicenseNumber, LicenseExpiresAt, Status)`
- `LocationEvents(Id, VehicleId, RecordedAt, Latitude, Longitude, Speed, Odometer)`
- `Trips(Id, VehicleId, DriverId, RouteId, Status, StartedAt, CompletedAt)`
- `Geofences(Id, Name, Geometry, EventType)`
- `Inspections(Id, VehicleId, DriverId, InspectionType, CompletedAt, Result)`
- `MaintenanceWorkOrders(Id, VehicleId, Type, Status, DueAt, CompletedAt, Cost)`

## Data Model Notes

- Enforce unique device or vehicle identifiers and index location events by `(VehicleId, RecordedAt)`.
- Keep raw telemetry immutable while treating current position and maintenance status as rebuildable projections.
- Store geofence geometry with a spatial index and retain alert event IDs for deduplication.

## Implementation Details

- Validate device timestamps, coordinates, and sequence numbers before persisting telemetry.
- Keep raw location events separate from current-vehicle projections and rebuild projections when needed.
- Process geofence and maintenance alerts through retryable jobs with clear stale-data indicators.

## MVP Plan

Use one telemetry source and focus on vehicles, trips, inspections, and basic maintenance reminders. Defer route optimization, predictive models, and driver scoring until location freshness and fleet permissions are reliable.

The MVP is complete when an operator can see the latest valid vehicle position, assign a trip, record an inspection, and receive a service reminder.

1. Add fleet, driver, trip, and inspection management.
2. Ingest location events and display current positions through SignalR.
3. Implement geofences, maintenance reminders, and basic alerts.
4. Add utilization, mileage, fuel, and cost reports with integration tests.

## Important Test Cases

- Test out-of-order GPS events, invalid coordinates, duplicate telemetry, geofence boundaries, and stale devices.
- Verify maintenance reminders, trip assignment, driver access, and alert retries during outages.

- Telemetry events are rejected when coordinates or timestamps are invalid.
- Duplicate device messages do not create duplicate location events.
- Drivers can access only assigned or authorized fleet data.
- Maintenance alerts respect mileage, time, and completed-work-order changes.
- Out-of-order location events do not move a vehicle backward incorrectly.

## Future Extensions

- Route optimization, driver mobile workflows, dashcam integration, predictive maintenance, EV charging, and fuel-card integrations.
