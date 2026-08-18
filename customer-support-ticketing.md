# Customer Support Ticketing System

A support workspace for receiving customer requests, assigning agents, managing service levels, and measuring resolution quality.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and background workers
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for queues, SLA timers, caches, and rate limits
- **Contracts:** JSON
- **Notifications:** Email provider behind a notification abstraction

## Core Features

1. Customer ticket submission through portal and email intake.
2. Queues, teams, assignment, priorities, tags, and statuses.
3. Agent replies, internal notes, attachments, and conversation history.
4. SLA policies for first response and resolution deadlines.
5. Canned replies, knowledge-base suggestions, and ticket linking.
6. Customer satisfaction surveys and agent performance reports.
7. Audit logs, escalation rules, and role-based administration.

## Suggested API

- `POST /api/tickets`
- `GET /api/tickets?status={status}&queue={queue}`
- `GET /api/tickets/{id}`
- `POST /api/tickets/{id}/messages`
- `POST /api/tickets/{id}/assign`
- `POST /api/tickets/{id}/close`
- `GET /api/reports/sla`
- `POST /api/email/inbound`

## API Design Notes

- Add `GET /api/queues` and `POST /api/tickets/{id}/attachments` for inbox configuration and message uploads.
- Use cursor pagination for ticket lists and message history, with `ProblemDetails` errors for invalid filters or unauthorized queues.
- Make `reopen`, survey submission, and assignment actions explicit state transitions rather than generic ticket updates.

## SQL Server Model

- `Tickets(Id, CustomerId, QueueId, Subject, Priority, Status, AssignedAgentId, CreatedAt, ClosedAt)`
- `TicketMessages(Id, TicketId, AuthorId, MessageType, Body, CreatedAt)`
- `TicketAttachments(Id, MessageId, StorageKey, ContentType, SizeBytes)`
- `Queues(Id, Name, TeamId, DefaultSlaPolicyId)`
- `SlaPolicies(Id, Name, FirstResponseMinutes, ResolutionMinutes)`
- `TicketSla(Id, TicketId, FirstResponseDueAt, ResolutionDueAt, FirstRespondedAt, ResolvedAt)`
- `TicketEvents(Id, TicketId, EventType, ActorId, PayloadJson, CreatedAt)`

## Data Model Notes

- Index tickets by `(QueueId, Status, UpdatedAt)` and messages by `(TicketId, CreatedAt)` for inbox and timeline queries.
- Make inbound provider message IDs unique so retries cannot create duplicate tickets or replies.
- Treat ticket events as append-only and derive SLA status from recorded deadlines and business-calendar rules.

## Redis Usage

- Queue unassigned tickets and notification jobs.
- Cache queue counts, agent availability, and ticket summaries.
- Store SLA timer schedules and publish approaching-deadline events.
- Apply inbound email and customer submission rate limits.

## Implementation Details

- Keep ticket messages append-oriented and record assignment, SLA, and status changes as events.
- Make inbound email processing idempotent using provider message identifiers.
- Run SLA timers and notifications through retryable jobs with business-calendar awareness.

## MVP Plan

Deliver a single inbound channel, agent inbox, assignment, replies, and status changes first. Add SLA automation, knowledge suggestions, and advanced reports only after ticket history and permissions are dependable.

The MVP is complete when a customer can submit a ticket, an authorized agent can resolve it, and every transition is visible in the conversation timeline.

1. Add customer, ticket, queue, and message CRUD.
2. Build agent inbox with filtering, assignment, and status changes.
3. Add email intake and outbound notification jobs.
4. Implement SLA calculation, escalation, and reporting.
5. Add canned replies, attachments, surveys, and integration tests.

## Important Test Cases

- Test duplicate inbound messages, reassignment races, SLA calendar boundaries, attachment failures, and reopen flows.
- Verify permissions remain correct in search, notifications, exports, and audit history.

- Customers can view only their own tickets; agents see only authorized queues.
- Email retries do not create duplicate tickets or messages.
- SLA calculations respect business hours, holidays, and priority.
- Closing a ticket records an immutable audit event.

## Future Extensions

- Omnichannel chat, phone integration, AI triage, customer self-service portals, multilingual support, and advanced workforce analytics.
