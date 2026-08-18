# REST Client (Postman MVP)

A lightweight API client for composing HTTP requests, sending them, and inspecting responses in a simple Postman-style workspace.

## Goals

- Create and send HTTP requests quickly.
- Support common request methods and headers.
- Edit query parameters and request bodies.
- Display response status, headers, and formatted JSON.
- Save reusable requests locally.

## Tech Stack

- **Frontend:** HTML, CSS, jQuery
- **Backend:** C# with ASP.NET Core
- **Data format:** JSON

## MVP Features

1. Request method selector: GET, POST, PUT, PATCH, and DELETE.
2. URL input with query-parameter editing.
3. Editable request headers.
4. JSON request-body editor.
5. Send request and show loading, success, and error states.
6. Response status, timing, headers, and body viewer.
7. Automatic JSON formatting with a plain-text fallback.
8. Save, rename, and delete requests.
9. Request history for the current user or browser session.
10. Copy request or response data to the clipboard.

## Suggested Layout

- **Request panel:** method, URL, parameters, headers, and body tabs.
- **Response panel:** status summary, response headers, and response body.
- **Sidebar:** saved requests and recent request history.

## Suggested API

- `POST /api/requests/send`
- `GET /api/requests`
- `POST /api/requests`
- `PUT /api/requests/{id}`
- `DELETE /api/requests/{id}`
- `GET /api/requests/history`
- `GET /health`

The backend should validate and proxy outbound requests rather than allowing the browser to handle every request directly. This avoids many CORS limitations and centralizes request restrictions.

## API Design Notes

- Add `POST /api/requests/{id}/duplicate`, `DELETE /api/requests/history/{id}`, and `POST /api/requests/{id}/cancel` for the saved-request lifecycle.
- Return a request execution ID so cancellation, timeout, and response retrieval are independently observable.
- Use `ProblemDetails` for validation and blocked-destination errors, and redact secret headers in every response and history route.

## C# Backend Responsibilities

- Validate URLs, methods, headers, and request-body size.
- Send outbound HTTP requests with `HttpClientFactory`.
- Apply request timeouts and cancellation.
- Return a normalized response model to the frontend.
- Prevent access to private network ranges and local metadata endpoints.
- Enforce allowlists, authentication rules, and rate limits.
- Store saved requests and history if persistence is enabled.

## JSON Response Model

```json
{
  "statusCode": 200,
  "reasonPhrase": "OK",
  "durationMs": 142,
  "headers": {
    "content-type": "application/json"
  },
  "body": {
    "message": "success"
  },
  "rawBody": "{\"message\":\"success\"}"
}
```

## Storage Options

For the first MVP, saved requests can use browser `localStorage` to keep the application small. A later backend-backed version can store collections, requests, environments, and history in SQL Server.

## Security Requirements

Test malformed URLs, private-network redirects, oversized responses, unsafe headers, cancellation, and upstream timeouts. Saved history must also be checked for secret redaction.

- Allow only `http` and `https` schemes.
- Block localhost, loopback, private, link-local, and cloud metadata addresses.
- Reject unsafe or oversized headers and bodies.
- Set strict outbound timeouts and response-size limits.
- Redact secrets from logs and saved history where possible.
- Add authentication before enabling server-side persistence.
- Apply per-user and per-IP rate limits.

## Suggested Data Model

- `SavedRequests(Id, UserId, Name, Method, Url, Body, CreatedAt, UpdatedAt)`
- `RequestHeaders(Id, SavedRequestId, Name, Value, IsSecret, SortOrder)`
- `RequestParameters(Id, SavedRequestId, Name, Value, SortOrder)`
- `RequestHistory(Id, UserId, SavedRequestId, Method, Url, SentAt, StatusCode, DurationMs)`
- `ResponseSnapshots(Id, HistoryId, StatusCode, ReasonPhrase, HeadersJson, BodyText, ContentType, CreatedAt)`
- `Collections(Id, UserId, Name, CreatedAt)`
- `CollectionRequests(CollectionId, SavedRequestId, SortOrder)`

Keep secrets redacted in history and separate request definitions from immutable response snapshots.

## Implementation Details

- Normalize requests before proxying and return a stable response envelope.
- Stream bounded response bodies, enforce cancellation, and redact credentials from history and logs.
- Keep saved requests versioned so edits do not change recorded history.

## MVP Plan

Start with one request editor and one response viewer before adding collections or persistence. Implement validation and cancellation before proxying arbitrary destinations, then add local saved requests after the request loop is reliable.

The MVP is complete when a user can compose, send, inspect, copy, save, and reload a request without losing headers, query parameters, or response details.

1. Build the HTML layout and responsive CSS.
2. Add jQuery request-state handling and form validation.
3. Implement the C# proxy endpoint with safe outbound-request validation.
4. Render response metadata and formatted JSON.
5. Add local saved requests and request history.
6. Add error handling, timeouts, and request cancellation.
7. Add tests for validation, proxying, JSON formatting, and blocked destinations.

## Future Extensions

- Collections and folders.
- Environment variables such as `{{baseUrl}}`.
- Bearer token, basic auth, and API-key helpers.
- Import and export using Postman-compatible JSON.
- Request tabs and parallel workspaces.
- cURL import and code generation.
- Optional SQL Server persistence and user accounts.
