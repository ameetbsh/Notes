# Task Management Application with Kanban Board

A team task manager for planning work, tracking progress, assigning ownership, and reviewing delivery metrics.

## Goals

- Make team work visible at a glance.
- Support fast drag-and-drop task movement without losing auditability.
- Keep board views responsive for small and large teams.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and SignalR
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for board caches, locks, and event fan-out
- **Contracts:** JSON

## Core Features

1. Workspaces, boards, columns, and membership roles.
2. Tasks with title, description, labels, assignee, priority, due date, and checklist.
3. Drag-and-drop ordering with optimistic UI updates.
4. Comments, mentions, attachments, and activity history.
5. Filters, saved views, search, and swimlanes.
6. Real-time board updates for collaborators.
7. Notifications for assignments, mentions, and due dates.

## Suggested API

- `GET /api/boards/{id}`
- `POST /api/boards/{id}/tasks`
- `PATCH /api/tasks/{id}`
- `POST /api/tasks/{id}/move`
- `POST /api/tasks/{id}/comments`
- `GET /api/boards/{id}/activity`
- `hub /hubs/boards`

## API Design Notes

- Add `GET /api/boards/{id}`, `POST /api/boards/{id}/tasks`, `POST /api/tasks/{id}/move`, and `POST /api/tasks/{id}/comments`.
- Return a board revision with mutations and reject stale bulk operations with a resync response.
- Use cursor pagination for activity and enforce board membership on every task, export, and live-update route.

## SQL Server Model

- `Workspaces(Id, Name, CreatedBy, CreatedAt)`
- `Boards(Id, WorkspaceId, Name, CreatedAt)`
- `BoardColumns(Id, BoardId, Name, Position, WipLimit)`
- `Tasks(Id, BoardId, ColumnId, Title, Description, Position, AssigneeId, DueDate, UpdatedAt)`
- `TaskLabels(TaskId, LabelId)`
- `TaskComments(Id, TaskId, UserId, Body, CreatedAt)`
- `TaskActivity(Id, TaskId, UserId, EventType, PayloadJson, CreatedAt)`

## Data Model Notes

- Enforce unique board membership and unique position tokens within a column at the appropriate revision.
- Keep task activity append-only so assignment, movement, and archival history can be audited.
- Index active tasks by `(BoardId, ColumnId, PositionToken)` and archive completed data separately from the live board.

## Redis Usage

- Cache board snapshots for fast initial loads.
- Use short-lived board locks or position versions during reorder operations.
- Publish task changes across API instances.
- Queue reminder and notification jobs.

## Implementation Details

- Use ordered position tokens instead of renumbering every card after each move.
- Broadcast board changes with revision numbers so clients can resync stale state.
- Enforce server-side permissions for bulk moves, imports, and task history.

## MVP Plan

Deliver board creation, columns, tasks, and drag-and-drop ordering before adding automations, dependencies, or advanced reporting. Keep permissions simple and explicit for the first release.

The MVP is complete when users can create, move, assign, filter, and reopen tasks with stable ordering and a recoverable activity history.

1. Build workspace, board, column, and task CRUD.
2. Add server-validated position changes and optimistic jQuery drag-and-drop.
3. Add filters, labels, comments, and activity history.
4. Add SignalR updates and notification jobs.
5. Add indexes, pagination, permissions, and integration tests.

## Important Test Cases

- Test simultaneous moves, empty columns, repeated ordering tokens, bulk actions, and archived tasks.
- Verify permissions apply to API calls, live updates, imports, and exports.

- A user can modify only boards where they have permission.
- Concurrent moves produce a stable, unique order.
- Refreshing after an optimistic failure restores the server state.
- WIP limits are enforced consistently by the API.

## Future Extensions

- Sprints, dependencies, recurring tasks, calendar and timeline views, automation rules, and time tracking.
