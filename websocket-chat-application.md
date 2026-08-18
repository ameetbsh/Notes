# WebSocket Chat Application

A real-time messaging application for direct messages, group conversations, presence, and searchable history.

## Goals

- Deliver messages in real time with reliable reconnect behavior.
- Support direct and group conversations.
- Persist message history and unread counts.
- Show online presence, typing indicators, and read receipts.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and SignalR/WebSockets
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for presence, connection mappings, and pub/sub
- **Contracts:** JSON

## Core Features

1. User registration and login through the JWT Token Service.
2. Conversation creation, membership, and role management.
3. Real-time send, edit, delete, and delivery events.
4. Unread counts, read receipts, typing indicators, and presence.
5. Message pagination, search, and attachment metadata.
6. Reconnect and offline message synchronization.
7. Mute, archive, block, and report controls.

## Suggested API and Events

- `GET /api/conversations`
- `POST /api/conversations`
- `GET /api/conversations/{id}/messages?before={cursor}`
- `POST /api/conversations/{id}/messages`
- `POST /api/conversations/{id}/read`
- `hub /hubs/chat`
- Events: `message.created`, `message.updated`, `message.deleted`, `presence.changed`, `typing.changed`

## API Design Notes

- Add `GET /api/conversations/{id}/messages?after={sequence}`, `POST /api/conversations/{id}/messages`, and `POST /api/messages/{id}/attachments`.
- Require client message IDs and return sequence numbers so reconnecting clients can reconcile duplicate sends.
- Keep history pagination on HTTP routes and presence, typing, and delivery acknowledgements on the hub.

## SQL Server Model

- `Users(Id, DisplayName, AvatarUrl, CreatedAt)`
- `Conversations(Id, Type, Title, CreatedBy, CreatedAt, UpdatedAt)`
- `ConversationMembers(ConversationId, UserId, Role, JoinedAt, LastReadMessageId)`
- `Messages(Id, ConversationId, SenderId, Body, CreatedAt, EditedAt, DeletedAt)`
- `MessageAttachments(Id, MessageId, StorageKey, ContentType, SizeBytes)`

## Data Model Notes

- Enforce unique client message IDs per conversation and index messages by `(ConversationId, SequenceNumber)`.
- Keep conversation membership and message history in durable storage; treat presence as an expiring projection.
- Store edits, deletions, and moderation actions as events so message history remains auditable.

## Redis Usage

- `chat:presence:{userId}` with a short expiry and heartbeat refresh.
- `chat:connections:{userId}` containing active connection IDs.
- `chat:typing:{conversationId}:{userId}` with a short expiry.
- Pub/sub for multi-instance message and presence fan-out.

## Implementation Details

- Persist messages before broadcasting so reconnecting clients recover a consistent sequence.
- Track presence with expiry while keeping the database as the source of message history.
- Authorize room membership on sends, history reads, and attachment operations.

## MVP Plan

Ship direct messaging and one room type first. Establish reconnect and message-history semantics before adding typing indicators, reactions, attachments, or moderation automation.

The MVP is complete when two clients can exchange ordered messages, reconnect without silent loss, and see authorization errors without exposing room contents.

1. Create authenticated conversation and message endpoints.
2. Add the SignalR hub and connection authorization.
3. Persist messages and implement cursor pagination.
4. Add the jQuery chat UI with reconnect and optimistic sending.
5. Add presence, unread counts, read receipts, and typing state.
6. Add integration tests for authorization, ordering, reconnect, and duplicate sends.

## Important Test Cases

- Test reconnects during sends, duplicate message IDs, room deletion, and attachment failures.
- Verify presence expiry, moderation, and history pagination under concurrent connections.

- A member cannot read or send in another conversation.
- Reconnecting clients do not lose messages or create duplicates.
- A stale presence heartbeat eventually marks a user offline.
- Messages remain correctly ordered when several clients send concurrently.

## Future Extensions

- Push notifications, reactions, threads, moderation, end-to-end encryption, and message retention policies.
