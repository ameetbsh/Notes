# Local Business Review Aggregator

A discovery service that combines public business information and reviews into searchable local profiles.

## Core Features

- Business profiles, categories, hours, locations, and contact details.
- Search by distance, category, rating, price, and opening status.
- Provider import with duplicate detection and source attribution.
- Review summaries, owner responses, reports, and moderation queues.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server with spatial queries
- **Search:** Elasticsearch and Redis

## Suggested API

- `GET /api/businesses?near={latitude},{longitude}&category={category}`
- `GET /api/businesses/{id}`
- `POST /api/businesses/{id}/reviews`
- `POST /api/reviews/{id}/report`
- `POST /api/businesses/{id}/owner-claims`
- `GET /api/businesses/{id}/hours`
- `POST /api/provider-syncs/{provider}`
- `GET /api/moderation/reports`
- `PATCH /api/moderation/reports/{id}`

Return source attribution and freshness on imported fields, and authorize owner and moderation routes separately from public search.

## Suggested Data Model

- `Businesses(Id, CanonicalName, Address, Latitude, Longitude, Category, Status)`
- `BusinessSources(Id, BusinessId, ProviderName, ExternalId, SourceHash, LastSyncedAt)`
- `BusinessHours(Id, BusinessId, DayOfWeek, OpensAt, ClosesAt, IsClosed)`
- `Users(Id, Email, Status, CreatedAt)`
- `Reviews(Id, BusinessId, UserId, Rating, Body, Source, Status, CreatedAt)`
- `ReviewReports(Id, ReviewId, ReporterId, Reason, Status, ResolvedAt)`
- `OwnerClaims(Id, BusinessId, UserId, VerificationStatus, VerifiedAt)`
- `BusinessChanges(Id, BusinessId, SourceId, ChangeType, PayloadJson, CreatedAt)`

Preserve source identifiers and attribution separately from canonical business fields so imports can be reconciled without erasing reviews.

## Implementation Details

- Store source identifiers, timestamps, and confidence when merging provider records.
- Separate imported facts from user reviews so refreshes cannot overwrite community content.
- Apply moderation, rate limits, and source-aware deletion handling before indexing results.

## MVP Plan

Focus on one source of business data, location search, profiles, and moderated reviews. Defer broad provider federation and automated sentiment analysis until identity and source attribution are stable.

The MVP is complete when a user can find a nearby business, distinguish source data from reviews, and report content through a trackable moderation workflow.

1. Import business records and normalize locations.
2. Add search, profile pages, reviews, and moderation.
3. Add source refresh jobs, alerts, and analytics.

## Important Tests

- Test duplicate providers, closed businesses, missing coordinates, abusive reviews, and source deletion.
- Verify refresh jobs preserve user content and moderation decisions when retried.

- Imported content retains source and update timestamps.
- Duplicate businesses merge without losing reviews or identifiers.
- Reported or defamatory content follows a review workflow.
