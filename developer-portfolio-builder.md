# Developer Portfolio Builder

A publishing tool for developers to create polished portfolios from projects, skills, experience, and technical writing.

## Core Features

- Profile, project, experience, education, and technology sections.
- Custom themes, responsive previews, SEO metadata, and custom domains.
- Markdown writing, image assets, contact forms, and analytics.
- Drafts, publishing workflow, version history, and export options.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery with server-rendered public pages
- **Database:** SQL Server
- **Storage:** Object storage for images and downloadable files
- **Publishing:** CDN or static-page deployment integration

## Suggested API

- `GET /api/portfolio`
- `PUT /api/portfolio/draft`
- `POST /api/portfolio/preview`
- `POST /api/portfolio/publish`
- `GET /api/portfolio/versions`
- `POST /api/portfolio/rollback/{versionId}`
- `POST /api/media`
- `POST /api/domains`
- `POST /api/contact-submissions`

Separate private draft routes from public published routes and return deployment status for asynchronous publishing.

## Suggested Data Model

- `Users(Id, Email, DisplayName, Status, CreatedAt)`
- `Portfolios(Id, UserId, Slug, Title, ThemeId, PublishedVersionId, Status)`
- `PortfolioVersions(Id, PortfolioId, VersionNumber, ContentJson, CreatedAt, PublishedAt)`
- `Projects(Id, PortfolioId, Name, Summary, RepositoryUrl, LiveUrl, SortOrder)`
- `ProjectTechnologies(ProjectId, TechnologyId)`
- `Technologies(Id, Name, Slug)`
- `MediaAssets(Id, PortfolioId, StorageKey, ContentType, Hash, AltText, CreatedAt)`
- `CustomDomains(Id, PortfolioId, Domain, VerificationTokenHash, VerifiedAt, Status)`
- `ContactSubmissions(Id, PortfolioId, SenderEmail, Body, Status, CreatedAt)`

Publish immutable portfolio versions and keep contact submissions separate from public profile content.

## Implementation Details

- Keep drafts separate from the published snapshot so edits can be previewed and rolled back safely.
- Sanitize Markdown, image metadata, contact submissions, and custom-domain configuration.
- Generate static pages asynchronously and report deployment status with a recoverable build log.

## MVP Plan

Start with profile content, projects, one theme, preview, and publishing. Defer custom domains, analytics, integrations, and theme marketplaces until draft isolation and safe rendering are proven.

The MVP is complete when a user can edit a private draft, preview it, publish a stable snapshot, and roll back without losing content.

1. Add accounts, profile content, projects, themes, and preview mode.
2. Implement publishing, custom domains, contact forms, and SEO settings.
3. Add analytics, versioning, imports, accessibility checks, and tests.

## Important Tests

- Test unsafe Markdown, malformed images, broken builds, and custom-domain verification failures.
- Verify publishing retries and rollbacks leave one clear, immutable public snapshot.

- Published pages escape user content and reject unsafe markup.
- Draft changes do not affect the currently published version.
- Custom-domain verification prevents unauthorized domain claims.
