# Smart Home Automation Dashboard

A single dashboard for monitoring connected devices, creating automations, and managing household access.

## Core Features

- Device discovery, status, rooms, capabilities, and health.
- Scenes and schedules for lights, climate, locks, and sensors.
- Rule builder with conditions, actions, delays, and notifications.
- Activity history, energy summaries, and household permissions.

## Tech Stack

- **Backend:** C# with ASP.NET Core and SignalR
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server and Redis
- **Protocols:** MQTT and provider-specific adapters

## Suggested API

- `POST /api/households/{id}/devices/discover`
- `GET /api/devices/{id}`
- `POST /api/devices/{id}/commands`
- `GET /api/devices/{id}/events`
- `POST /api/scenes`
- `POST /api/scenes/{id}/run`
- `POST /api/automation-rules`
- `PATCH /api/automation-rules/{id}`
- `GET /api/households/{id}/activity`

Return command execution status separately from device-reported state and require an idempotency key for commands.

## Suggested Data Model

- `Households(Id, Name, OwnerId, CreatedAt)`
- `HouseholdMembers(HouseholdId, UserId, Role, JoinedAt, RevokedAt)`
- `Devices(Id, HouseholdId, Provider, ExternalId, RoomId, Status, LastSeenAt)`
- `DeviceCapabilities(Id, DeviceId, CapabilityType, SchemaJson, Version)`
- `Rooms(Id, HouseholdId, Name)`
- `Scenes(Id, HouseholdId, Name, Status)`
- `SceneActions(Id, SceneId, DeviceId, CommandJson, SortOrder)`
- `AutomationRules(Id, HouseholdId, TriggerJson, ConditionJson, Status)`
- `CommandExecutions(Id, DeviceId, RuleId, IdempotencyKey, Status, SentAt, CompletedAt)`
- `DeviceEvents(Id, DeviceId, EventType, PayloadJson, OccurredAt)`

Use provider and external-device IDs as a unique pair per household; retain command executions separately from device-reported state.

## Implementation Details

- Use provider adapters so device commands and capability discovery remain consistent across protocols.
- Queue commands with timeouts, retries, and idempotency keys; never assume a command succeeded from dispatch alone.
- Keep automation execution auditable and prevent rules from triggering themselves indefinitely.

## MVP Plan

Support a small set of device types and scenes before building a general rule language. Prove device identity, command status, and safe retries before adding remote access or energy optimization.

The MVP is complete when a household can add a device, run a scene, observe success or failure, and revoke another member’s access.

1. Implement device registry and live status updates.
2. Add scenes, schedules, rules, and notifications.
3. Add audit logs, access control, retries, and integration tests.

## Important Tests

- Test offline devices, duplicate commands, rule cycles, revoked members, and provider timeouts.
- Verify retries report unknown command state instead of falsely claiming a device changed.

- Commands require authorization and are idempotent where possible.
- Offline devices do not cause automation loops.
- Secrets and device credentials never appear in logs.
