# AI-powered Image Recognition Tool

A web application for uploading images, running classification or object detection, and reviewing results with confidence scores.

## Goals

- Accept images safely and process them asynchronously.
- Return useful, explainable recognition results.
- Let users review, correct, and export predictions.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API and a worker service
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server for jobs, labels, and feedback
- **Fast state:** Redis for job queues, progress, and result caching
- **Contracts:** JSON
- **Model runtime:** ONNX Runtime or an internal HTTP inference service
- **File storage:** Object storage for image binaries; SQL Server stores metadata only

## Core Features

1. Secure image upload with type and size validation.
2. Classification and object-detection job modes.
3. Progress updates and retryable background processing.
4. Result overlays, labels, confidence scores, and filtering.
5. User corrections and feedback for evaluation datasets.
6. Search by label, date, confidence, or job status.
7. JSON and CSV result export.

## Suggested API

- `POST /api/images`
- `POST /api/recognition-jobs`
- `GET /api/recognition-jobs/{id}`
- `GET /api/recognition-jobs/{id}/results`
- `POST /api/results/{id}/feedback`
- `GET /api/recognition-jobs/{id}/events`

## API Design Notes

- Add `POST /api/images`, `GET /api/recognition-jobs/{id}`, and `POST /api/predictions/{id}/feedback` to make upload, status, and correction explicit.
- Return model version, confidence, and result status in a stable response envelope.
- Use signed upload URLs, per-user quotas, and asynchronous job resources instead of holding upload requests open.

## SQL Server Model

- `Images(Id, UserId, StorageKey, ContentType, SizeBytes, Sha256, CreatedAt)`
- `RecognitionJobs(Id, ImageId, ModelVersion, Status, ErrorMessage, CreatedAt, CompletedAt)`
- `Predictions(Id, JobId, Label, Confidence, X, Y, Width, Height)`
- `PredictionFeedback(Id, PredictionId, UserId, CorrectLabel, CreatedAt)`
- `Models(Id, Name, Version, Status, CreatedAt)`

## Data Model Notes

- Enforce unique image hashes per user or tenant and unique `(JobId, Label)` prediction identifiers where appropriate.
- Treat recognition jobs and model versions as immutable inputs to a result; corrections belong in a separate feedback table.
- Store image metadata in SQL Server and originals or derivatives behind private object-storage keys.

## Redis Usage

- Queue pending job IDs and track progress.
- Cache completed results by image hash and model version.
- Store short-lived upload tokens and request rate limits.
- Publish job progress to connected browser clients.

## Implementation Details

- Process uploads asynchronously and retain model version, confidence, and input metadata.
- Keep originals private and generate bounded derivatives for previews and review.
- Provide a human correction path that separates approved labels from predictions.

## MVP Plan

Choose one image domain and one model provider for the first slice. Expose confidence and review states before adding custom training, batch processing, or multiple model versions.

The MVP is complete when an uploaded image produces a traceable result, a reviewer can correct it, and the corrected label is never confused with the original prediction.

1. Implement upload validation and object-storage integration.
2. Add job creation and a worker consuming Redis-backed jobs.
3. Run a small ONNX model and persist normalized predictions.
4. Build the jQuery result viewer with overlay coordinates.
5. Add retries, cancellation, feedback, and export.
6. Test malformed files, duplicate hashes, worker failures, and authorization.

## Security and Privacy

- Never trust the client MIME type or file extension.
- Scan uploads, enforce image dimensions and decompression limits, and isolate processing.
- Avoid logging image contents or personal data.
- Add retention and deletion controls for uploaded files.

## Test Expansion

- Test corrupt or ambiguous images, provider timeouts, low-confidence results, and model changes.
- Verify deletion removes derivatives and reviewer corrections remain separate from predictions.

## Future Extensions

- Custom model uploads, batch processing, active learning, OCR, document extraction, and model evaluation dashboards.
