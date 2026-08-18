# Digital Wellbeing Tracker

A privacy-conscious app for helping people understand and shape their screen time, focus, sleep, and notification habits.

## Core Features

- Daily screen-time, app-use, focus, and notification summaries.
- Personal goals, quiet hours, focus sessions, and gentle reminders.
- Trends, journal entries, habit correlations, and weekly reviews.
- Local-first collection with optional encrypted synchronization.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Storage:** SQL Server with an optional browser-local cache
- **Jobs:** Background workers for summaries and reminders

## Suggested API

- `POST /api/activity-events`
- `GET /api/summaries/daily?from={date}&to={date}`
- `POST /api/goals`
- `PATCH /api/goals/{id}`
- `POST /api/focus-sessions`
- `POST /api/focus-sessions/{id}/complete`
- `GET /api/journal-entries?from={date}&to={date}`
- `POST /api/data-requests`
- `GET /api/privacy/consent`

Make collection and sharing consent explicit in responses and provide an asynchronous export or deletion status resource.

## Suggested Data Model

- `Users(Id, Email, TimeZone, ConsentVersion, CreatedAt)`
- `ActivitySources(Id, UserId, SourceType, Status, ConnectedAt, RevokedAt)`
- `ActivityEvents(Id, SourceId, AppIdentifier, StartedAt, EndedAt, NotificationCount)`
- `Goals(Id, UserId, Metric, TargetValue, Period, StartsOn, EndsOn, Status)`
- `FocusSessions(Id, UserId, StartedAt, EndedAt, Mode, Completed)`
- `DailySummaries(Id, UserId, SummaryDate, ScreenMinutes, FocusMinutes, NotificationCount, RulesVersion)`
- `JournalEntries(Id, UserId, EntryDate, Body, Mood, CreatedAt)`
- `DataRequests(Id, UserId, RequestType, Status, CompletedAt)`

Keep raw activity retention separate from derived summaries and store consent and calculation versions with user data.

## Implementation Details

- Aggregate raw activity into daily summaries without exposing unnecessary app-level detail.
- Version goals and calculation rules so historical reports remain explainable.
- Make collection, synchronization, export, and deletion controls visible and reversible.

## MVP Plan

Begin with voluntary activity input, goals, focus sessions, and weekly summaries. Defer passive monitoring and social comparisons until consent, deletion, and interpretation safeguards are complete.

The MVP is complete when a user can understand a week of activity, change a goal, and remove or export the underlying data.

1. Add manual and imported activity events with consent controls.
2. Build goals, focus sessions, summaries, and privacy settings.
3. Add synchronization, exports, retention controls, and tests.

## Important Tests

- Test empty days, daylight-saving changes, duplicate activity events, and deleted source data.
- Verify opt-in sharing, exports, and deletion remove raw data as well as derived summaries.

- Data collection is opt-in and can be deleted or exported.
- Time-zone changes do not corrupt daily summaries.
- Shared or public views never expose raw activity details.
