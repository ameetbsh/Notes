# Remote Team Retrospective Tool

A private collaboration space for running structured retrospectives, grouping feedback, and tracking improvement actions.

## Core Features

- Templates for start-stop-continue, 4Ls, and custom formats.
- Anonymous or attributed cards, voting, grouping, and facilitation timers.
- Action items with owners, due dates, status, and follow-up reminders.
- Team history, trend summaries, permissions, and exports.

## Tech Stack

- **Backend:** C# with ASP.NET Core and SignalR
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Live state:** Redis for rooms, votes, and presence

## Suggested API

- `POST /api/teams/{id}/retrospectives`
- `GET /api/retrospectives/{id}`
- `POST /api/retrospectives/{id}/cards`
- `POST /api/cards/{id}/votes`
- `POST /api/retrospectives/{id}/groups`
- `POST /api/retrospectives/{id}/close-voting`
- `POST /api/retrospectives/{id}/action-items`
- `PATCH /api/action-items/{id}`
- `GET /api/retrospectives/{id}/events`

Hide author fields in participant responses when anonymous mode is active and enforce phase transitions on all write routes.

## Suggested Data Model

- `Teams(Id, OrganizationId, Name, Status, CreatedAt)`
- `TeamMembers(TeamId, UserId, Role, JoinedAt)`
- `Retrospectives(Id, TeamId, FacilitatorId, TemplateType, Phase, StartsAt, ClosedAt)`
- `RetroCards(Id, RetrospectiveId, AuthorId, Category, Body, IsAnonymous, Status, CreatedAt)`
- `Votes(Id, RetroCardId, UserId, CreatedAt)`
- `CardGroups(Id, RetrospectiveId, Name, SortOrder)`
- `CardGroupItems(CardGroupId, RetroCardId)`
- `ActionItems(Id, RetrospectiveId, OwnerId, Description, DueAt, Status)`
- `RetroEvents(Id, RetrospectiveId, ActorId, EventType, PayloadJson, CreatedAt)`

Keep author identity protected in normal views while retaining restricted audit data for moderation and abuse handling.

## Implementation Details

- Use room phases to prevent late edits from changing a closed voting round unexpectedly.
- Hide author identity at the presentation layer while retaining restricted moderation audit data.
- Persist actions separately from retrospective cards so follow-up survives archival.

## MVP Plan

Ship one retrospective room with cards, anonymity, voting, grouping, and action items. Defer analytics, integrations, and custom facilitation rules until the session lifecycle is reliable.

The MVP is complete when a team can run a private session from opening through action follow-up without leaking authorship.

1. Add teams, rooms, templates, cards, voting, and grouping.
2. Implement live collaboration, timers, and facilitator controls.
3. Add action tracking, history, exports, and tests.

## Important Tests

- Test anonymous mode, duplicate votes, late cards, closed-room edits, and reconnecting participants.
- Verify action ownership remains visible only to authorized team members after archival.

- Anonymous cards cannot be linked to authors through normal user views.
- Votes are limited, idempotent, and updated in real time.
- Closed retrospectives become immutable except for action updates.
