# CRM Pipeline Manager

A sales workspace for managing accounts, contacts, opportunities, activities, and revenue forecasts.

## Core Features

- Accounts, contacts, leads, opportunities, and custom fields.
- Configurable pipelines, stages, probabilities, and ownership.
- Tasks, calls, email notes, reminders, and activity timelines.
- Forecasts, dashboards, imports, duplicate detection, and audit history.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Cache and jobs:** Redis and background workers

## Suggested API

- `GET /api/accounts?query={query}&ownerId={ownerId}`
- `POST /api/accounts`
- `POST /api/accounts/{id}/contacts`
- `POST /api/opportunities`
- `PATCH /api/opportunities/{id}/stage`
- `POST /api/opportunities/{id}/activities`
- `GET /api/pipelines/{id}/forecast`
- `POST /api/imports/contacts`
- `GET /api/opportunity-events?opportunityId={opportunityId}`

Apply the same ownership rules to search, exports, dashboards, and detail endpoints; use idempotency keys for imports.

## Suggested Data Model

- `Organizations(Id, Name, Status, CreatedAt)`
- `Users(Id, OrganizationId, Name, Email, Role, Status)`
- `Accounts(Id, OrganizationId, OwnerId, Name, Industry, Status, CreatedAt)`
- `Contacts(Id, AccountId, Name, Email, Phone, Role)`
- `Pipelines(Id, OrganizationId, Name, IsDefault)`
- `PipelineStages(Id, PipelineId, Name, SortOrder, Probability)`
- `Opportunities(Id, AccountId, PipelineStageId, OwnerId, Amount, Currency, ExpectedCloseAt, Status)`
- `Activities(Id, OrganizationId, UserId, AccountId, OpportunityId, Type, DueAt, CompletedAt)`
- `OpportunityEvents(Id, OpportunityId, ActorId, EventType, PayloadJson, CreatedAt)`

Use organization-scoped unique keys for external imports and retain stage changes as events for forecast explainability.

## Implementation Details

- Keep stage transitions and forecast changes in an append-only activity timeline.
- Use idempotent imports with field-level conflict rules and duplicate-review queues.
- Apply row-level authorization consistently to search, exports, dashboards, and API responses.

## MVP Plan

Deliver accounts, contacts, opportunities, one pipeline, activities, and basic forecasting first. Defer marketing automation, complex territory rules, and external sync until ownership and duplicate handling are dependable.

The MVP is complete when a sales user can move an opportunity, record an activity, filter a pipeline, and explain the forecast from its source records.

1. Build account, contact, opportunity, and pipeline CRUD.
2. Add activities, assignment, filtering, and forecasts.
3. Add imports, notifications, permissions, and integration tests.

## Important Tests

- Test duplicate imports, deleted owners, invalid stage transitions, and forecast boundary values.
- Verify filters, exports, dashboards, and search apply the same ownership rules as record views.

- Users see only records allowed by team and ownership rules.
- Stage changes preserve audit history and recalculate forecasts.
- Imports are idempotent and flag likely duplicate contacts.
