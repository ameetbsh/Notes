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
