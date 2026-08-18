# Freelance Gig Board

A marketplace connecting clients with independent professionals for short-term projects and ongoing work.

## Core Features

- Freelancer profiles, skills, portfolios, rates, and availability.
- Client briefs, proposals, milestones, messaging, and search filters.
- Contracts, escrow or payment integration, reviews, and dispute handling.
- Notifications, moderation, identity verification, and reporting.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Search:** Elasticsearch
- **Payments:** Provider abstraction with webhook processing

## Suggested API

- `GET /api/freelancers?skill={skill}&availability={availability}`
- `POST /api/projects`
- `GET /api/projects/{id}`
- `POST /api/projects/{id}/proposals`
- `POST /api/proposals/{id}/accept`
- `POST /api/contracts/{id}/milestones`
- `POST /api/milestones/{id}/approve`
- `POST /api/contracts/{id}/complete`
- `POST /api/contracts/{id}/reviews`
- `POST /api/webhooks/payment-provider`

Keep proposals and contract messages private to participants, and make milestone and payment state transitions idempotent.

## Suggested Data Model

- `Users(Id, Email, Name, AccountType, Status, CreatedAt)`
- `FreelancerProfiles(Id, UserId, Bio, HourlyRate, Currency, Availability, VerificationStatus)`
- `Skills(Id, Name, Slug)`
- `FreelancerSkills(FreelancerId, SkillId, Proficiency)`
- `Projects(Id, ClientId, Title, Description, Budget, Status, CreatedAt)`
- `Proposals(Id, ProjectId, FreelancerId, Price, Message, Status, SubmittedAt)`
- `Contracts(Id, ProjectId, ClientId, FreelancerId, Status, StartedAt, CompletedAt)`
- `Milestones(Id, ContractId, Title, Amount, DueAt, Status, ApprovedAt)`
- `Reviews(Id, ContractId, AuthorId, SubjectId, Rating, Body, CreatedAt)`

Keep proposals private to project participants and make reviews possible only after a contract reaches completion.

## Implementation Details

- Separate public profiles, private proposals, contracts, and payment records by permission boundary.
- Treat milestone approvals and payment webhooks as idempotent state transitions.
- Preserve messages and dispute evidence under a retention policy suitable for support reviews.

## MVP Plan

Start with profiles, project briefs, proposals, messaging, and a simple completed-project review flow. Defer escrow, disputes, identity verification, and ranking algorithms until the marketplace permissions are solid.

The MVP is complete when a client can select a proposal, communicate privately, mark work complete, and leave a review tied to that engagement.

1. Build profiles, project briefs, search, proposals, and messaging.
2. Add contracts, milestones, payments, and reviews.
3. Add moderation, disputes, notifications, and tests.

## Important Tests

- Test withdrawn proposals, expired contracts, milestone disputes, and incomplete profiles.
- Verify payment, review, messaging, and moderation retries preserve engagement boundaries.

- Payment webhooks are authenticated and idempotent.
- Users cannot message or access private project data without authorization.
- Reviews are tied to completed engagements and cannot be freely manipulated.
