# Digital Asset Management Platform

A searchable repository for storing, organizing, transforming, approving, and distributing an organization’s digital files.

## Goals

- Give teams one reliable source for brand and operational assets.
- Make assets easy to find through metadata, collections, and permissions.
- Track versions, approvals, usage, and expiration across channels.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **File storage:** S3-compatible object storage
- **Search and processing:** Elasticsearch with asynchronous workers
- **Cache:** Redis

## Core Features

1. Multipart upload with resumable transfers and virus scanning.
2. Folders, collections, tags, custom metadata, and full-text search.
3. Automatic image, video, and document previews and derivatives.
4. Version history, check-in and check-out, and asset replacement.
5. Review, approval, expiration, and publishing workflows.
6. Fine-grained sharing, download links, and tenant isolation.
7. Usage analytics, audit logs, retention policies, and duplicate detection.

## Suggested API

- `POST /api/assets/uploads`
- `POST /api/assets/{id}/complete`
- `GET /api/assets?query={query}&tag={tag}`
- `GET /api/assets/{id}/download`
- `POST /api/assets/{id}/versions`
- `POST /api/assets/{id}/submit-review`
- `POST /api/assets/{id}/approve`
- `GET /api/assets/{id}/audit-events`
- `GET /health`

## API Design Notes

- Add `POST /api/assets/uploads/complete`, `GET /api/assets/{id}/versions`, and `POST /api/assets/{id}/share` to complete the upload and sharing lifecycle.
- Return upload and derivative-processing status as resources that can be polled or subscribed to.
- Support range downloads and cursor pagination for search results; never place storage keys in public responses.

## SQL Server Model

- `Assets(Id, OwnerId, Name, AssetType, Status, CurrentVersionId, CreatedAt)`
- `AssetVersions(Id, AssetId, StorageKey, SizeBytes, Hash, CreatedBy, CreatedAt)`
- `AssetMetadata(Id, AssetId, Key, Value)`
- `Tags(Id, Name)`
- `AssetTags(AssetId, TagId)`
- `Collections(Id, OwnerId, Name, Visibility)`
- `CollectionAssets(CollectionId, AssetId)`
- `AssetReviews(Id, AssetId, ReviewerId, Status, Comment, CreatedAt)`
- `AssetEvents(Id, AssetId, ActorId, EventType, MetadataJson, CreatedAt)`

## Data Model Notes

- Enforce one current version per asset and unique content hashes within the appropriate tenant scope.
- Keep metadata and tags queryable in SQL Server while storing binary content and derivatives in object storage.
- Model approval and expiration as state transitions with actor and timestamp fields, not as untracked flags.

## Security Decisions

- Keep files outside the web root and issue short-lived authorized download URLs.
- Validate file types by content, scan uploads, and enforce size and quota limits.
- Apply least-privilege sharing and immutable audit records for downloads and changes.
- Encrypt data in transit and at rest, and redact sensitive metadata from logs.

## Implementation Details

- Complete uploads through a state machine so partial files cannot become published versions.
- Generate previews and search metadata asynchronously, retaining processor and version information.
- Use short-lived download grants and log every access, share, and approval action.

## MVP Plan

Prioritize secure upload, metadata, search, preview, download, and version history. Keep advanced video processing, rights management, CDN publishing, and AI tagging out of the first release.

The MVP is complete when a user can upload an asset, find it, approve a version, share it temporarily, and audit who downloaded it.

1. Implement upload, storage, previews, asset CRUD, and versioning.
2. Add metadata, tags, collections, search, and permission checks.
3. Add review workflows, expiring links, audit logs, and background processing.
4. Add retention rules, duplicate detection, analytics, and integration tests.

## Important Test Cases

- Test interrupted uploads, duplicate hashes, version races, preview failures, expired links, and retention jobs.
- Verify search, derivatives, downloads, and approvals enforce the same permissions.

- Unauthorized users cannot discover, preview, or download restricted assets.
- Failed or interrupted uploads do not produce usable incomplete versions.
- A new version preserves prior versions and changes only the current pointer.
- Expired links and assets cannot be downloaded.
- Search results respect tenant, collection, and asset-level permissions.

## Future Extensions

- Video transcription, AI-generated tags, creative approvals, CDN publishing, brand portals, DAM-to-CMS connectors, and rights-management alerts.
