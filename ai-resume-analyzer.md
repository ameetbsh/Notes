# AI Resume Analyzer

A career tool that extracts resume content, compares it with job descriptions, and gives actionable suggestions.

## Core Features

- Parse PDF and DOCX resumes into structured profiles.
- Compare skills, experience, and keywords with a job description.
- Highlight missing evidence and provide rewrite suggestions.
- Track versions and export an improved resume.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Storage:** SQL Server and object storage
- **AI:** LLM provider behind a prompt and privacy abstraction

## Suggested API

- `POST /api/resumes`
- `POST /api/resumes/{id}/versions`
- `POST /api/resumes/{id}/analyze`
- `GET /api/analyses/{id}`
- `GET /api/analyses/{id}/findings`
- `PATCH /api/analysis-findings/{id}`
- `POST /api/resumes/{id}/export`
- `DELETE /api/resumes/{id}`

Use asynchronous analysis resources with explicit status and model metadata; never return generated findings as an unreviewable replacement document.

## Suggested Data Model

- `Resumes(Id, UserId, Status, CurrentVersionId, CreatedAt, DeletedAt)`
- `ResumeVersions(Id, ResumeId, VersionNumber, StorageKey, FileHash, CreatedAt)`
- `ResumeSections(Id, ResumeVersionId, SectionType, Content, PageNumber, SortOrder)`
- `JobDescriptions(Id, UserId, Title, Company, SourceText, CreatedAt)`
- `Analyses(Id, ResumeVersionId, JobDescriptionId, ModelVersion, Status, CreatedAt)`
- `AnalysisFindings(Id, AnalysisId, Category, Evidence, Suggestion, Confidence, Status)`

Keep original files in private object storage and use hashes and version numbers to make uploads and analyses idempotent.

## Implementation Details

- Persist extraction, comparison, and suggestion stages separately so each can be retried or reviewed.
- Retain page references and model metadata to make generated findings explainable.
- Encrypt documents, apply quotas, and make provider data retention explicit.

## MVP Plan

Support one resume format and one job-description comparison flow first. Keep rewrite suggestions reviewable and defer ranking, automatic applications, and broad labor-market predictions.

The MVP is complete when a user can upload a resume, compare it with a role, inspect evidence for each finding, and export an approved revision.

1. Add secure resume upload and text extraction.
2. Implement job-description comparison and explainable findings.
3. Add version history, redaction, exports, and usage limits.

## Important Tests

- Test scanned, malformed, oversized, and password-protected documents with safe failure messages.
- Verify repeated analysis is deterministic for the same input, model version, and prompt version.

- Uploaded files are size-limited, scanned, and access-controlled.
- Suggestions are grounded in supplied content and never invent qualifications.
- Deleted resumes and extracted text are removed according to retention policy.

## Processing Workflow

1. Store the original file in private object storage and create a processing job.
2. Extract text and sections, preserving page and paragraph references for explanations.
3. Normalize skills and dates, then compare the profile with the selected job description.
4. Save findings separately from generated suggestions so users can review or reject each change.

## Product Safeguards

- Clearly label automated feedback as suggestions rather than hiring predictions.
- Let users correct extracted sections and regenerate only the affected analysis.
- Encrypt uploaded documents, apply per-user quotas, and avoid retaining provider prompts unnecessarily.
