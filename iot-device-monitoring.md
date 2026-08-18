# IoT Device Monitoring System

A monitoring platform for registering devices, ingesting telemetry, detecting threshold violations, and presenting current and historical health.

## Goals

- Ingest device data reliably even when devices disconnect.
- Provide current status and useful historical trends.
- Alert operators quickly while preserving a complete event trail.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and background workers
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server for devices, telemetry aggregates, and alerts
- **Fast state:** Redis for latest readings, device presence, queues, and pub/sub
- **Contracts:** JSON telemetry and command messages
- **Device transport:** MQTT gateway or HTTP ingestion endpoint

## Core Features

1. Device registration, credentials, groups, and metadata.
2. Telemetry ingestion with schema and timestamp validation.
3. Live device status, last-seen time, and battery/signal indicators.
4. Configurable thresholds and alert rules.
5. Historical charts with hourly and daily aggregation.
6. Maintenance notes, acknowledgements, and alert escalation.
7. Optional downlink commands with audit logging.

## Suggested API

- `POST /api/devices`
- `GET /api/devices/{id}`
- `POST /api/telemetry`
- `GET /api/devices/{id}/telemetry?from={date}&to={date}`
- `POST /api/alert-rules`
- `POST /api/alerts/{id}/acknowledge`
- `POST /api/devices/{id}/commands`
- `GET /api/stream` for live dashboard events

## API Design Notes

- Add `POST /api/devices`, `POST /api/telemetry`, and `GET /api/devices/{id}/telemetry` for registration and historical readings.
- Authenticate devices independently from dashboard users and validate payload schemas before queueing events.
- Return command status separately from device state, with idempotency keys for repeated commands.

## SQL Server Model

- `Devices(Id, DeviceKey, Name, Model, GroupId, Status, LastSeenAt, CreatedAt)`
- `TelemetryReadings(Id, DeviceId, RecordedAt, MetricName, NumericValue, TextValue)`
- `TelemetryAggregates(DeviceId, MetricName, BucketStart, MinValue, MaxValue, AverageValue, SampleCount)`
- `AlertRules(Id, UserId, MetricName, Operator, Threshold, DurationSeconds, Enabled)`
- `Alerts(Id, DeviceId, RuleId, Status, ObservedValue, OpenedAt, AcknowledgedAt, ClosedAt)`
- `DeviceCommands(Id, DeviceId, CommandJson, Status, CreatedAt, CompletedAt)`

## Data Model Notes

- Enforce unique device keys within an organization and index readings by `(DeviceId, RecordedAt)`.
- Partition or archive high-volume readings by time while keeping aggregates rebuildable from retained events.
- Store alert transitions and command idempotency keys separately from the latest device projection.

## Redis Usage

- `iot:latest:{deviceId}:{metric}` for current readings with expiry.
- `iot:presence:{deviceId}` refreshed by telemetry heartbeats.
- Streams or lists for ingestion and command queues.
- Pub/sub for live dashboard updates and alert notifications.
- Distributed locks for one active aggregation job per device window.

## Implementation Details

- Validate device identity and payload schema before accepting telemetry.
- Store raw events separately from aggregates so rollups can be rebuilt.
- Use retention tiers for high-volume telemetry and alert on stale heartbeats.

## MVP Plan

Start with one device protocol, one telemetry schema, and threshold alerts. Add dashboards and retention controls after ingestion is durable; defer device commands until identity and authorization are mature.

The MVP is complete when valid telemetry is searchable, stale devices are visible, and an alert can be acknowledged without duplicating notifications.

1. Add device registration and authenticated ingestion.
2. Validate JSON telemetry and write a durable ingestion path.
3. Cache latest readings and publish live updates.
4. Implement threshold rules, alert lifecycle, and acknowledgements.
5. Add historical queries and background aggregation.
6. Test duplicate messages, out-of-order timestamps, bursts, disconnects, and authorization.

## Reliability and Security

- Use device-specific credentials or certificates and rotate them.
- Make ingestion idempotent with a device message ID.
- Apply payload-size limits and per-device rate limits.
- Separate hot latest-state reads from durable historical storage.
- Define retention, downsampling, and backpressure policies before production.

## Test Expansion

- Test out-of-order telemetry, duplicates, malformed payloads, clock drift, and burst traffic.
- Verify alert deduplication, device isolation, retention deletion, and command authorization.

## Future Extensions

- Firmware management, device provisioning, geospatial views, predictive maintenance, rules workflows, and multi-tenant operations.
