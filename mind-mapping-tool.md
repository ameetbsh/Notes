# Collaborative Mind Mapping Tool

A real-time visual workspace for creating mind maps, connecting ideas, attaching notes, and collaborating with a team.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and SignalR
- **Frontend:** HTML, CSS, jQuery, and SVG or Canvas for the map surface
- **Persistence:** SQL Server
- **Fast state:** Redis for active rooms, locks, presence, and event fan-out
- **Contracts:** JSON node, edge, and operation payloads

## Core Features

1. Create maps with nodes, branches, labels, colors, and icons.
2. Pan, zoom, collapse branches, and search map content.
3. Drag nodes and reconnect edges with server validation.
4. Real-time cursors, selections, comments, and activity history.
5. Roles for owner, editor, commenter, and viewer.
6. Templates, autosave, revision history, duplicate, and export.
7. Keyboard-friendly node creation and navigation.

## Suggested API and Hub

- `POST /api/maps`
- `GET /api/maps/{id}`
- `POST /api/maps/{id}/share`
- `POST /api/maps/{id}/operations`
- `GET /api/maps/{id}/revisions`
- `hub /hubs/maps`
- Events: `node.created`, `node.updated`, `node.moved`, `edge.updated`, `presence.changed`

## API Design Notes

- Add `GET /api/maps/{id}`, `POST /api/maps/{id}/nodes`, `POST /api/maps/{id}/edges`, and `POST /api/maps/{id}/operations`.
- Return map revision and operation IDs so clients can acknowledge, retry, or resync safely.
- Keep exports asynchronous for large maps and require map permission for embeds and downloads.

## SQL Server Model

- `Maps(Id, OwnerId, Title, Revision, CreatedAt, UpdatedAt)`
- `MapMembers(MapId, UserId, Permission, CreatedAt)`
- `MapNodes(Id, MapId, ParentNodeId, Label, PositionX, PositionY, StyleJson, UpdatedAt)`
- `MapEdges(Id, MapId, SourceNodeId, TargetNodeId, Label)`
- `MapOperations(Id, MapId, Revision, UserId, OperationJson, CreatedAt)`
- `MapComments(Id, MapId, NodeId, UserId, Body, ResolvedAt)`

## Data Model Notes

- Use stable node and edge IDs so labels, comments, and references survive moves and merges.
- Enforce one map revision sequence and retain operation IDs for duplicate detection during reconnects.
- Keep soft-deleted nodes long enough for collaboration recovery and audit, then clean them by retention policy.

## Redis Usage

- Track active map rooms, users, and connection IDs.
- Cache the latest map snapshot for fast loads.
- Use short-lived locks for compaction and revision updates.
- Publish operations across multiple application instances.

## Implementation Details

- Represent nodes and edges with stable identifiers so moves and merges do not break references.
- Persist collaboration operations with revisions and compact snapshots for loading large maps.
- Enforce map permissions on exports, embeds, and real-time edits.

## MVP Plan

Begin with nodes, edges, labels, and manual layout in a single shared map. Defer templates, AI suggestions, offline editing, and complex diagram semantics until collaboration recovery works.

The MVP is complete when collaborators can edit the same map, reconnect, export it, and recover from a stale revision without losing accepted changes.

1. Implement map CRUD, nodes, edges, and permissions.
2. Build the browser canvas with pan, zoom, selection, and drag operations.
3. Add SignalR broadcasting with revision acknowledgements.
4. Add comments, presence, autosave, and revision history.
5. Add import/export and tests for concurrent edits and invalid graph changes.

## Important Test Cases

- Test concurrent node moves, cycles, deleted parents, reconnect recovery, and large-map exports.
- Verify permissions apply to live edits, history, embeds, and downloads.

- Users cannot edit maps without permission.
- Node positions remain stable after reconnect and replay.
- Deleting a parent handles its child nodes according to a defined policy.
- Cycles are rejected when the map is configured as a tree.

## Future Extensions

- Presentation mode, voting, AI-assisted clustering, task conversion, integrations, and offline editing.
