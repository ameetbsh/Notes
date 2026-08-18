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
