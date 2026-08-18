# Social Media Analytics Dashboard

A reporting workspace that collects social metrics, normalizes them, and presents useful trends for campaigns and accounts.

## Goals

- Combine metrics from multiple platforms into one comparable model.
- Make campaign performance understandable through trends and breakdowns.
- Keep imported data traceable to its source and collection time.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and scheduled workers
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server for normalized metrics and reports
- **Fast state:** Redis for connector rate limits, job queues, and dashboard cache
- **Contracts:** JSON from provider APIs and internal endpoints

## Core Features

1. Connect social accounts using provider OAuth flows.
2. Import profiles, posts, campaigns, and daily metrics.
3. Normalize reach, impressions, clicks, reactions, comments, and shares.
4. Filter dashboards by account, campaign, post, date, and platform.
5. Compare periods and export CSV/JSON reports.
6. Schedule report generation and email delivery.
7. Track connector failures, API quotas, and data freshness.

## Suggested API

- `POST /api/social/connections`
- `GET /api/social/accounts`
- `POST /api/social/sync`
- `GET /api/analytics/overview?from={date}&to={date}`
- `GET /api/analytics/posts`
- `POST /api/reports`
- `GET /api/reports/{id}`

## API Design Notes

- Add `POST /api/connections`, `POST /api/connections/{id}/sync`, `GET /api/sync-jobs/{id}`, and `GET /api/metrics/export`.
- Return freshness, source, and completeness metadata with dashboard metrics; use cursor pagination for posts or event details.
- Scope connection, sync, and export routes to the owning organization and redact provider credentials from all responses.

## SQL Server Model

- `SocialConnections(Id, UserId, Provider, ExternalAccountId, TokenReference, Status)`
- `SocialAccounts(Id, ConnectionId, Name, Handle, Platform)`
- `SocialPosts(Id, SocialAccountId, ExternalPostId, PublishedAt, ContentPreview)`
- `MetricSnapshots(Id, PostId, MetricDate, Reach, Impressions, Clicks, Reactions, Comments, Shares)`
- `Campaigns(Id, UserId, Name, StartDate, EndDate)`
- `PostCampaigns(PostId, CampaignId)`
- `SyncRuns(Id, ConnectionId, Status, StartedAt, CompletedAt, ErrorMessage)`

## Data Model Notes

- Enforce unique provider account identifiers and unique metric records by account, metric, period, and source revision.
- Store raw provider payload references separately from normalized metrics so mappings can be rerun.
- Mark sync cursors, freshness, and partial failures on each account rather than inferring health from cached rows.

## Redis Usage

- Rate-limit each provider connection and preserve quota state.
- Queue incremental sync jobs and prevent duplicate runs.
- Cache common dashboard queries with date-range keys.
- Store short-lived OAuth state and CSRF values.

## Implementation Details

- Normalize provider metrics into a versioned internal model with source timestamps.
- Run ingestion through retryable jobs with quotas, cursors, and duplicate-event protection.
- Mark estimated or incomplete metrics clearly when an integration is delayed.

## MVP Plan

Support one provider and a small set of well-defined metrics first. Build a visible sync status and raw-source inspection view before adding cross-network scoring or automated recommendations.

The MVP is complete when a user can connect an account, request a date range, understand metric freshness, and export the same numbers shown in the dashboard.

1. Define the normalized metric contract and one provider adapter.
2. Implement encrypted token references and OAuth callback validation.
3. Add scheduled incremental sync and SQL Server upserts.
4. Build dashboard tables, charts, filters, and exports with jQuery.
5. Add freshness indicators, retry handling, and connector tests.

## Important Test Cases

- Test expired credentials, revoked provider access, pagination gaps, duplicate events, and backfills.
- Verify partial syncs identify missing periods and never replace newer data with stale values.

- OAuth state and callback account matching are enforced.
- Sync retries do not duplicate posts or metric snapshots.
- Provider rate limits pause and resume jobs correctly.
- Dashboard totals match the normalized source records.

## Future Extensions

- More providers, sentiment analysis, anomaly alerts, content tagging, attribution, and client-facing report portals.
