# Fitness and Nutrition Tracker

A personal health tracking application for workouts, meals, goals, measurements, and progress trends.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for dashboard caches, reminders, and daily summaries
- **Contracts:** JSON

## Core Features

1. User goals, profile, units, and privacy settings.
2. Workout plans, exercises, sets, reps, duration, and personal records.
3. Food entries, recipes, serving sizes, calories, and macronutrients.
4. Daily targets for calories, protein, water, sleep, and activity.
5. Weight and body-measurement tracking with trend charts.
6. Calendar history, reminders, streaks, and CSV export.
7. Coach or household sharing with explicit permissions.

## Suggested API

- `GET /api/fitness/dashboard?date={date}`
- `POST /api/workouts`
- `POST /api/workouts/{id}/complete`
- `POST /api/food-entries`
- `POST /api/measurements`
- `PUT /api/goals`
- `GET /api/progress?from={date}&to={date}`

## API Design Notes

- Add `GET /api/foods/search`, `POST /api/imports`, and `POST /api/sharing-invitations` for the core tracking workflow.
- Include units, calculation-version metadata, and source in measurement and nutrition responses.
- Scope every endpoint to the authenticated user and use asynchronous job status for bulk or wearable imports.

## SQL Server Model

- `UserProfiles(UserId, Height, BirthDate, Units, ActivityLevel)`
- `Goals(Id, UserId, GoalType, TargetValue, StartDate, EndDate, Status)`
- `Exercises(Id, Name, MuscleGroup, Equipment)`
- `Workouts(Id, UserId, PlanName, PerformedAt, DurationMinutes)`
- `WorkoutSets(Id, WorkoutId, ExerciseId, SetNumber, Repetitions, Weight, DurationSeconds)`
- `FoodEntries(Id, UserId, FoodName, ServingSize, Calories, Protein, Carbohydrates, Fat, ConsumedAt)`
- `Measurements(Id, UserId, MeasurementType, Value, RecordedAt)`

## Data Model Notes

- Store measurements and food quantities with explicit units and source timestamps; do not overwrite imported history.
- Version food calculations and daily summaries so changes to reference data can be explained.
- Index user records by `(UserId, RecordedAt)` and enforce tenant ownership on every health-data query.

## Redis Usage

- Cache daily dashboard summaries and common food searches.
- Schedule reminder and streak recalculation jobs.
- Use idempotency keys for wearable or bulk imports.
- Cache short-lived sharing invitations.

## Implementation Details

- Store measurements with units, dates, and source so imported and manual values remain comparable.
- Keep nutrition calculations versioned when food databases or serving assumptions change.
- Make health sharing explicitly opt-in and exportable.

## MVP Plan

Focus on manual activity, meal, and goal tracking before device integrations. Establish units, date handling, and privacy controls before adding coaching or automated health recommendations.

The MVP is complete when a user can record a day, review trends, correct an entry, and export their data with calculations remaining consistent.

1. Add profile, goals, exercises, and workout logging.
2. Add food and nutrition entry with daily totals.
3. Add measurements, charts, reminders, and exports.
4. Add sharing permissions and background summary jobs.
5. Test unit conversions, date boundaries, duplicate imports, and privacy rules.

## Important Safety Decision

Test empty records, unit-conversion boundaries, duplicate imports, daylight-saving changes, and deletion of derived summaries. Verify targets remain informational and never present a diagnosis.

Present targets as tracking guidance, not medical advice. Avoid diagnosing conditions, and provide deletion and export controls for sensitive health data.

## Future Extensions

- Wearable integrations, barcode scanning, meal planning, coach subscriptions, and adaptive plans.
