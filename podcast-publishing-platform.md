# Podcast Publishing Platform

A creator workspace for recording workflows, episode publishing, distribution, and audience analytics.

## Core Features

- Shows, seasons, episodes, guests, artwork, and transcripts.
- Audio upload, validation, loudness checks, and processing jobs.
- RSS feed generation with episode scheduling and episode notes.
- Subscriber analytics, comments, embeds, and team roles.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Storage:** SQL Server and object storage
- **Processing:** Background workers and CDN delivery

## Suggested API

- `POST /api/shows`
- `POST /api/shows/{id}/episodes`
- `POST /api/episodes/{id}/audio`
- `POST /api/episodes/{id}/validate`
- `POST /api/episodes/{id}/schedule`
- `POST /api/episodes/{id}/publish`
- `GET /api/shows/{id}/rss.xml`
- `GET /api/episodes/{id}/processing-status`
- `GET /api/shows/{id}/analytics`

Keep unpublished episodes private and make feed generation reflect only the published episode snapshot.

## Suggested Data Model

- `Users(Id, Email, DisplayName, CreatedAt)`
- `Shows(Id, OwnerId, Title, Description, ArtworkKey, Status, CreatedAt)`
- `ShowMembers(ShowId, UserId, Role)`
- `Seasons(Id, ShowId, Number, Title, Status)`
- `Episodes(Id, SeasonId, Title, Description, Status, ScheduledAt, PublishedAt, CurrentVersionId)`
- `EpisodeVersions(Id, EpisodeId, AudioKey, DurationSeconds, FileHash, TranscriptKey, CreatedAt)`
- `RssFeeds(Id, ShowId, FeedUrl, Slug, Status, LastPublishedAt)`
- `AudienceEvents(Id, ShowId, EpisodeId, EventType, Provider, OccurredAt)`

Keep published episode versions immutable and generate feeds from the published snapshot rather than mutable draft fields.

## Implementation Details

- Validate audio duration, codecs, loudness, and metadata before publishing a feed entry.
- Use immutable episode versions so a published enclosure remains reproducible.
- Run transcoding, transcript generation, and feed refreshes as observable background jobs.

## MVP Plan

Start with one show, audio upload, episode metadata, RSS publishing, and scheduled release. Defer live recording, monetization, multi-network distribution, and advanced analytics.

The MVP is complete when a creator can upload a valid episode, preview its feed entry, publish it once, and update metadata without breaking subscribers.

1. Build show and episode management with secure audio uploads.
2. Generate standards-compliant RSS feeds and publish schedules.
3. Add transcripts, analytics, collaboration, and moderation.

## Important Tests

- Test corrupt audio, invalid metadata, duplicate enclosures, schedule changes, and feed limits.
- Verify processing retries cannot publish an episode twice or expose private drafts.

- Feed output remains valid when optional metadata is absent.
- Uploads are scanned, size-limited, and private until published.
- Scheduled publishing uses the configured time zone consistently.
