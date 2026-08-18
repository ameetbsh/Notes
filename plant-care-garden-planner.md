# Plant Care and Garden Planner

A gardening companion for cataloging plants, planning beds, scheduling care, and learning from seasonal observations.

## Core Features

- Plant catalog with varieties, sunlight, soil, watering, and hardiness data.
- Garden beds, containers, planting dates, spacing, and companion planting.
- Watering, fertilizing, pruning, harvesting, and pest reminders.
- Photos, growth journals, weather context, and household collaboration.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Jobs:** Redis-backed reminders and seasonal tasks

## Suggested API

- `POST /api/gardens`
- `POST /api/gardens/{id}/beds`
- `POST /api/gardens/{id}/plants`
- `GET /api/plants/{id}/care-tasks?from={date}&to={date}`
- `POST /api/plants/{id}/care-events`
- `POST /api/plants/{id}/observations`
- `POST /api/plants/{id}/pest-reports`
- `GET /api/gardens/{id}/calendar`

Return task due dates in the garden owner’s time zone and distinguish reference recommendations from personal observations.

## Suggested Data Model

- `Users(Id, Email, DisplayName, TimeZone, CreatedAt)`
- `Gardens(Id, UserId, Name, Location, HardinessZone, Status)`
- `GardenBeds(Id, GardenId, Name, BedType, SunExposure, SoilType)`
- `Plants(Id, GardenId, Variety, CommonName, PlantedOn, LocationId, Status)`
- `CarePlans(Id, PlantId, TaskType, IntervalDays, NextDueAt, Active)`
- `CareEvents(Id, PlantId, CarePlanId, TaskType, CompletedAt, Notes)`
- `Observations(Id, PlantId, PhotoKey, Notes, ObservedAt)`
- `PestReports(Id, PlantId, Symptoms, Severity, Status, CreatedAt)`

Store reference plant data separately from user observations so recommendation updates cannot rewrite a gardener’s history.

## Implementation Details

- Store care events with plant, schedule, unit, and local-season context.
- Generate reminders from user settings without overwriting manually recorded observations.
- Keep reference recommendations separate from user data and label weather-derived guidance.

## MVP Plan

Focus on plant records, garden locations, recurring care tasks, and photos. Defer automated diagnosis, community features, and complex seasonal recommendations until reminders are trustworthy.

The MVP is complete when a gardener can create a plant, receive a correctly timed task, record the result, and review its history.

1. Build plant, garden, bed, and planting management.
2. Add care schedules, reminders, photos, and journals.
3. Add local-weather suggestions, sharing, and tests.

## Important Tests

- Test missing planting dates, skipped tasks, seasonal boundaries, duplicate reminders, and deleted plants.
- Verify shared gardens enforce roles for edits, photos, and care-history exports.

- Reminders account for planting dates and the user’s time zone.
- Shared gardens enforce member permissions.
- Recommendations distinguish user observations from reference data.
