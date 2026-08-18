# Neighborhood Community Board

A local communication platform for announcements, recommendations, events, lost-and-found posts, and mutual help.

## Core Features

- Verified neighborhood membership and location-scoped communities.
- Posts, comments, reactions, polls, events, and direct messages.
- Categories for announcements, safety, services, items, and volunteering.
- Reporting, moderation queues, notifications, and digest emails.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Live features:** SignalR and Redis
- **Notifications:** Email and push provider abstraction

## Suggested API

- `GET /api/neighborhoods`
- `POST /api/neighborhoods/{id}/membership-requests`
- `GET /api/neighborhoods/{id}/feed?category={category}`
- `POST /api/neighborhoods/{id}/posts`
- `POST /api/posts/{id}/comments`
- `POST /api/posts/{id}/reports`
- `POST /api/neighborhoods/{id}/events`
- `GET /api/moderation/reports`
- `PATCH /api/moderation/reports/{id}`

Enforce verified membership before feed access and return moderation status without revealing reporter identity to post authors.

## Suggested Data Model

- `Neighborhoods(Id, Name, Boundary, VerificationPolicy, Status)`
- `Users(Id, Email, DisplayName, Status, CreatedAt)`
- `Memberships(Id, NeighborhoodId, UserId, VerificationMethod, Status, VerifiedAt)`
- `Posts(Id, NeighborhoodId, AuthorId, Category, Title, Body, Status, CreatedAt)`
- `Comments(Id, PostId, AuthorId, Body, Status, CreatedAt)`
- `Reports(Id, ReporterId, TargetType, TargetId, Reason, Status, ResolvedAt)`
- `ModerationActions(Id, TargetType, TargetId, ModeratorId, Action, Reason, CreatedAt)`
- `Events(Id, NeighborhoodId, OrganizerId, Title, StartsAt, EndsAt, Status)`

Apply neighborhood membership at query time and retain moderation actions separately from user-generated content.

## Implementation Details

- Enforce neighborhood scope at query time rather than filtering unauthorized posts after retrieval.
- Give moderation actions explicit states, reasons, appeal paths, and audit records.
- Rate-limit invitations, direct messages, and reports to reduce abuse without blocking ordinary participation.

## MVP Plan

Begin with verified neighborhoods, posts, comments, reports, and moderation. Defer classifieds, direct messaging, recommendation feeds, and extensive notifications until abuse controls are working.

The MVP is complete when residents can participate in their neighborhood, report harmful content, and understand the resulting moderation state.

1. Add neighborhoods, verification, posts, comments, and feeds.
2. Implement events, reports, moderation, and notifications.
3. Add search, digests, private groups, and tests.

## Important Tests

- Test unverified addresses, blocked users, deleted posts, report bursts, and neighborhood boundaries.
- Verify moderation retries do not duplicate notices and private messages remain isolated.

- Users cannot join or read a neighborhood outside their verified scope.
- Reported posts follow transparent moderation states and audit history.
- Blocked users cannot contact or mention one another.
