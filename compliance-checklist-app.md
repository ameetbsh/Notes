# Compliance Checklist App

A workflow tool for turning regulatory or internal requirements into assigned, auditable compliance work.

## Core Features

- Frameworks, controls, checklists, owners, due dates, and evidence requests.
- Recurring reviews, approvals, exceptions, risk ratings, and remediation plans.
- Evidence uploads, version history, comments, notifications, and dashboards.
- Immutable audit logs, exports, and role-based access.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Storage:** Object storage for evidence files
- **Jobs:** Redis-backed reminders

## Suggested API

- `GET /api/frameworks`
- `POST /api/assessments`
- `GET /api/assessments/{id}/controls`
- `PATCH /api/control-assessments/{id}`
- `POST /api/control-assessments/{id}/evidence`
- `POST /api/control-assessments/{id}/review`
- `POST /api/control-assessments/{id}/exceptions`
- `GET /api/assessments/{id}/export`
- `GET /api/audit-events?assessmentId={assessmentId}`

Require organization membership for every route and make evidence upload, review, and exception actions auditable.

## Suggested Data Model

- `Organizations(Id, Name, Status, CreatedAt)`
- `Frameworks(Id, Name, Version, Status, PublishedAt)`
- `Controls(Id, FrameworkId, Code, Requirement, Guidance, Version)`
- `Assessments(Id, OrganizationId, FrameworkId, PeriodStart, PeriodEnd, Status)`
- `ControlAssessments(Id, AssessmentId, ControlId, OwnerId, Status, DueAt, RiskLevel)`
- `Evidence(Id, ControlAssessmentId, StorageKey, Hash, ExpiresAt, UploadedBy, CreatedAt)`
- `Reviews(Id, ControlAssessmentId, ReviewerId, Decision, Comment, DecidedAt)`
- `Exceptions(Id, ControlAssessmentId, Reason, Mitigation, ApprovedBy, ExpiresAt)`
- `AuditEvents(Id, OrganizationId, ActorId, EventType, TargetId, MetadataJson, CreatedAt)`

Version frameworks and controls so historical assessments remain tied to the requirements in force at the time.

## Implementation Details

- Version frameworks and controls so completed assessments remain tied to their original requirements.
- Store evidence metadata, approvals, exceptions, and due-date changes in an audit timeline.
- Use background reminders with deduplication and escalation rules rather than direct request-time sends.

## MVP Plan

Deliver frameworks, controls, owners, evidence uploads, reviews, and due dates first. Defer automated control testing and broad compliance imports until evidence retention and approval history are reliable.

The MVP is complete when an organization can complete a control, approve evidence, record an exception, and export an audit-ready history.

1. Build frameworks, controls, assignments, evidence, and status workflows.
2. Add reviews, exceptions, approvals, dashboards, and reminders.
3. Add imports, exports, retention policies, and tests.

## Important Tests

- Test overdue, waived, repeated, and version-migrated controls with missing or expired evidence.
- Verify approval, exception, reminder, and export jobs are retry-safe and auditable.

- Evidence is accessible only to authorized organizations and reviewers.
- Completed controls retain their evidence and approval history.
- Recurring tasks do not create duplicates during job retries.
