# AI Meeting Notes Summarizer

A meeting workspace that turns recordings or transcripts into summaries, decisions, action items, and searchable knowledge.

## Core Features

- Audio or transcript upload with speaker labels and timestamps.
- Summaries, decisions, risks, questions, and assigned action items.
- Review and correction workflow before sharing generated notes.
- Search across meetings, integrations, retention rules, and exports.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and background workers
- **Frontend:** HTML, CSS, jQuery
- **Storage:** SQL Server and encrypted object storage
- **AI:** Speech-to-text and LLM providers behind abstractions

## Suggested API

- `POST /api/meetings`
- `POST /api/meetings/{id}/transcript`
- `GET /api/meetings/{id}/processing-status`
- `GET /api/meetings/{id}/notes`
- `POST /api/meetings/{id}/notes/regenerate`
- `PATCH /api/action-items/{id}`
- `POST /api/meetings/{id}/share`

Return processing jobs with a status resource and require meeting membership for transcripts, notes, and action items.

## Suggested Data Model

- `Meetings(Id, OrganizationId, Title, StartedAt, EndedAt, TimeZone, Status)`
- `Participants(Id, MeetingId, UserId, DisplayName, Role)`
- `TranscriptVersions(Id, MeetingId, StorageKey, Language, Provider, ModelVersion, CreatedAt)`
- `TranscriptSegments(Id, TranscriptVersionId, SpeakerId, StartsAt, EndsAt, Text, Confidence)`
- `GeneratedNotes(Id, MeetingId, TranscriptVersionId, Summary, Status, PromptVersion, CreatedAt)`
- `ActionItems(Id, MeetingId, GeneratedNoteId, OwnerId, Description, DueAt, Status)`

Use a transcript version as the source for notes and action items so regenerated output never overwrites reviewed history.

## Implementation Details

- Store transcript segments with timestamps so every generated claim can link back to source text.
- Make processing jobs retryable and keep provider, model, prompt version, and confidence metadata.
- Require review or explicit sharing permission before notes and action items reach the wider workspace.

## MVP Plan

Start with transcript upload, one summary format, source timestamps, review, and export. Defer live meeting bots, broad integrations, and autonomous task creation until factual grounding is measurable.

The MVP is complete when a reviewer can verify each important note against the transcript before sharing it.

1. Add secure transcript upload and asynchronous processing.
2. Generate structured notes with citations to transcript timestamps.
3. Add human review, sharing, action tracking, and tests.

## Important Tests

- Test empty, noisy, multilingual, and very long transcripts without losing timestamps.
- Verify retries do not duplicate notes, charges, notifications, or action items.

- Generated claims link to source transcript content or are marked uncertain.
- Meeting data is visible only to authorized participants.
- Failed processing can be retried without duplicate notes or charges.
