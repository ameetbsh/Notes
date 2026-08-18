# Real-time Collaborative Document Editor

A browser-based editor where multiple users can edit shared documents and see changes without refreshing.

## Goals

- Provide low-latency collaborative editing.
- Preserve document history and recover from conflicts.
- Support sharing, permissions, comments, and revision restore.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and SignalR
- **Frontend:** HTML, CSS, jQuery, and a contenteditable editor surface
- **Persistence:** SQL Server
- **Fast state:** Redis for document rooms, presence, and distributed coordination
- **Contracts:** JSON operation and snapshot payloads

## Core Features

1. Create, rename, archive, and share documents.
2. Roles for owner, editor, commenter, and viewer.
3. Real-time cursor and selection presence.
4. Conflict-safe text operations with revision numbers.
5. Autosave, revision history, and restore.
6. Comments anchored to document ranges.
7. Connection recovery with missed-operation replay.

## Suggested API and Hub

- `POST /api/documents`
- `GET /api/documents/{id}`
- `GET /api/documents/{id}/revisions`
- `POST /api/documents/{id}/share`
- `hub /hubs/documents`
- Hub messages: `join`, `operation`, `presence`, `acknowledge`

## API Design Notes

- Use revision tokens on document reads and writes; return `409 Conflict` with the current revision when a client edits stale state.
- Keep `join`, `operation`, `acknowledge`, and `presence` hub messages correlated by operation ID and document ID.
- Paginate comments and revision history independently from the live operation stream.

## Data Model

- `Documents(Id, OwnerId, Title, CurrentRevision, CreatedAt, UpdatedAt)`
- `DocumentMembers(DocumentId, UserId, Permission, CreatedAt)`
- `DocumentSnapshots(DocumentId, Revision, ContentJson, CreatedAt)`
- `DocumentOperations(Id, DocumentId, Revision, UserId, OperationJson, CreatedAt)`
- `Comments(Id, DocumentId, UserId, StartOffset, EndOffset, Body, ResolvedAt)`

## Data Model Notes

- Enforce one current revision per document and unique `(DocumentId, Revision)` operation numbers.
- Keep snapshots and operations append-oriented; compact only after all connected clients acknowledge a revision.
- Index document membership by `(UserId, DocumentId)` for authorization and workspace listing.

## Redis Usage

- `doc:room:{documentId}` for active participants and connection IDs.
- `doc:lock:{documentId}` for short-lived coordination during compaction.
- `doc:revision:{documentId}` for fast current-revision lookup.
- Pub/sub for broadcasting operations across API instances.

## Implementation Details

- Assign each operation a document version and handle stale edits deterministically.
- Persist periodic snapshots alongside an append-only operation log for recovery.
- Expire abandoned presence records and authorize document access independently of live connections.

## MVP Plan

Begin with plain-text or Markdown editing and a single collaboration model. Stabilize versioning, reconnect recovery, and conflict handling before introducing rich formatting, comments, or offline merges.

The MVP is complete when concurrent edits converge to the same document and a reconnecting client can recover from its last acknowledged revision.

1. Build document CRUD and permission checks.
2. Define insert, delete, and retain operations as JSON.
3. Add server-side revision validation and operation broadcasting.
4. Implement the jQuery editor, presence indicators, and reconnect flow.
5. Persist operations and periodically create snapshots.
6. Add tests for concurrent edits, authorization, replay, and restore.

## Design Decision

Start with operational transformation for a single text field and explicit revision numbers. Keep the operation contract isolated so a CRDT implementation can be evaluated later without changing document permissions or storage APIs.

## Test Expansion

- Test concurrent inserts, deletes, reconnects, duplicate operations, and snapshot recovery.
- Verify unauthorized edits and partial persistence cannot corrupt document state.

## Future Extensions

- Rich text formatting, offline editing, mentions, templates, export to PDF, and workspace-level administration.
