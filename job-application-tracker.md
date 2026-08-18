# Job Application Tracker

A private workspace for organizing job searches, tailoring applications, scheduling interviews, and tracking follow-ups.

## Core Features

- Companies, roles, contacts, job descriptions, and application stages.
- Resume and cover-letter versions with role-specific notes.
- Interview schedules, preparation questions, tasks, and reminders.
- Offer comparisons, compensation details, documents, and analytics.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Storage:** Object storage for private documents
- **Optional AI:** Local or provider-backed drafting assistant

## Implementation Details

- Keep applications, document versions, interviews, and offers as separate records linked by role.
- Encrypt private documents and make exports explicit rather than exposing them through search.
- Preserve stage history and reminder completion so users can explain gaps in the process.

## MVP Plan

Start with roles, application stages, contacts, notes, documents, and reminders. Defer job-board ingestion and AI drafting until private document handling and stage history are dependable.

The MVP is complete when a user can track an application from discovery through offer or rejection and recover every prior document version.

1. Add job records, stages, contacts, notes, and document attachments.
2. Implement reminders, interview planning, and application history.
3. Add offer comparison, exports, privacy controls, and tests.

## Important Tests

- Test duplicate roles, missing companies, rejected uploads, and transitions backward in the pipeline.
- Verify document downloads, exports, and reminders remain private and retry-safe.

- Documents and notes remain private to the owning user.
- Stage changes preserve timestamps and history.
- Imported job descriptions are stored without trusting external HTML.
