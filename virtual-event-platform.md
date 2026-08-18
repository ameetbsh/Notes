# Virtual Event Platform

A platform for hosting online conferences, workshops, networking sessions, and sponsor experiences.

## Core Features

- Event registration, ticket tiers, schedules, speakers, and sessions.
- Live streaming, moderated chat, Q&A, polls, and attendance tracking.
- Breakout rooms, one-to-one networking, sponsor booths, and recordings.
- Notifications, accessibility settings, analytics, and post-event surveys.

## Tech Stack

- **Backend:** C# with ASP.NET Core and SignalR
- **Frontend:** HTML, CSS, jQuery
- **Storage:** SQL Server and object storage
- **Live media:** Managed streaming provider

## Suggested API

- `POST /api/events`
- `POST /api/events/{id}/sessions`
- `POST /api/events/{id}/registrations`
- `GET /api/events/{id}/schedule`
- `POST /api/sessions/{id}/join`
- `POST /api/sessions/{id}/chat-messages`
- `POST /api/chat-messages/{id}/moderate`
- `POST /api/sessions/{id}/attendance/heartbeat`
- `GET /api/events/{id}/analytics`

Authorize session access from event registration and role, and deduplicate attendance heartbeats by connection key.

## Suggested Data Model

- `Organizations(Id, Name, Status, CreatedAt)`
- `Events(Id, OrganizationId, Title, StartsAt, EndsAt, TimeZone, Status)`
- `Sessions(Id, EventId, Title, StartsAt, EndsAt, AccessLevel, StreamUrl, Status)`
- `Speakers(Id, Name, Bio, ContactEmail)`
- `SessionSpeakers(SessionId, SpeakerId)`
- `Registrations(Id, EventId, UserId, TicketType, Status, RegisteredAt)`
- `SessionAttendance(Id, SessionId, UserId, ConnectionKey, JoinedAt, LeftAt)`
- `ChatMessages(Id, SessionId, UserId, Body, ModerationStatus, CreatedAt)`
- `ModerationActions(Id, TargetType, TargetId, ModeratorId, Action, Reason, CreatedAt)`

Separate event registration from session access and deduplicate attendance by session, user, and connection key.

## Implementation Details

- Treat registration and session access as separate permissions so private rooms remain isolated.
- Persist attendance events with connection identifiers and deduplicate reconnects.
- Moderate live chat and Q&A through rate-limited queues with an auditable decision trail.

## MVP Plan

Start with scheduled sessions, registration, a live stream embed, moderated chat, and attendance. Defer breakout rooms, sponsor marketplaces, networking algorithms, and recordings until the core event path is reliable.

The MVP is complete when a registered attendee can join an authorized session, participate safely, and receive an accurate attendance record.

1. Add event, session, registration, and speaker management.
2. Implement live sessions, chat moderation, and attendance events.
3. Add recordings, sponsor pages, surveys, and tests.

## Important Tests

- Test late registration, private sessions, reconnecting attendees, chat bursts, and stream failure.
- Verify attendance and moderation jobs are deduplicated when clients reconnect or retry.

- Private sessions enforce registration and role checks.
- Chat moderation handles bursts and preserves an audit trail.
- Attendance counts are deduplicated across reconnects.
