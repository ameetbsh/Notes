# Audio-to-Text Transcription Service

A service for uploading audio, producing timestamped transcripts, and exporting searchable text and captions.

## Core Features

- Secure upload with format validation, size limits, and resumable transfers.
- Asynchronous transcription with language and speaker-diarization options.
- Timestamped editing, search, confidence indicators, and human corrections.
- SRT/VTT/TXT/JSON exports, webhooks, usage metering, and retention controls.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and background workers
- **Frontend:** HTML, CSS, jQuery
- **Storage:** SQL Server and object storage
- **Processing:** Speech provider abstraction with Redis queues

## Suggested API

- `POST /api/transcriptions`
- `GET /api/transcriptions/{id}`
- `GET /api/transcriptions/{id}/segments`
- `POST /api/transcriptions/{id}/reprocess`
- `PATCH /api/transcript-segments/{id}`
- `POST /api/transcriptions/{id}/exports`
- `GET /api/transcriptions/{id}/exports/{exportId}`
- `POST /api/webhooks/transcription-provider`

Create a job resource for uploads and return provider failures as retryable status fields rather than hiding them in a generic 500 response.

## Suggested Data Model

- `TranscriptionJobs(Id, UserId, SourceKey, SourceHash, Status, Language, CreatedAt, CompletedAt)`
- `AudioFiles(Id, TranscriptionJobId, ContentType, DurationSeconds, SizeBytes, StorageKey)`
- `TranscriptVersions(Id, TranscriptionJobId, Provider, ModelVersion, CreatedAt, IsCurrent)`
- `TranscriptSegments(Id, TranscriptVersionId, SpeakerLabel, StartsAt, EndsAt, Text, Confidence)`
- `TranscriptEdits(Id, TranscriptSegmentId, UserId, PreviousText, NewText, CreatedAt)`
- `Exports(Id, TranscriptVersionId, Format, StorageKey, Status, CreatedAt)`

Retain immutable provider output and store human edits as a separate version or edit history.

## Implementation Details

- Track upload, transcription, review, export, and deletion as explicit job states.
- Preserve provider, model, language, confidence, and timestamp metadata with each transcript version.
- Apply quotas before processing and make webhook delivery authenticated and replay-safe.

## MVP Plan

Support one audio provider, asynchronous jobs, timestamped transcripts, and basic exports. Defer diarization, live transcription, custom vocabularies, and billing until retries and quotas are reliable.

The MVP is complete when a customer can submit audio, monitor processing, edit the result, and download a versioned transcript.

1. Add uploads, jobs, provider integration, and transcript storage.
2. Build timestamped editor, exports, and webhook notifications.
3. Add speaker labels, quotas, billing, retention, and tests.

## Important Tests

- Test silence, overlapping speakers, unsupported codecs, and transcripts that exceed job limits.
- Verify cancellation and provider retries cannot create duplicate transcript versions.

- Jobs are idempotent and can recover from provider failures.
- Audio and transcripts remain isolated between customers.
- Webhooks are authenticated and do not expose transcript contents unnecessarily.
