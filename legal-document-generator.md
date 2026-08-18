# Legal Document Generator

A guided drafting platform that creates customizable legal-document templates with review, versioning, and signing workflows.

## Core Features

- Question-based forms for agreements, notices, policies, and letters.
- Versioned templates with clauses, conditional sections, and approvals.
- Document preview, DOCX/PDF export, comments, and e-signature integration.
- Organization workspaces, access controls, retention, and audit history.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Storage:** Object storage for generated files
- **Rendering:** Template engine and document conversion worker

## Implementation Details

- Version templates, clauses, answers, and generated documents independently for reproducibility.
- Require explicit review before a generated document can enter signing or external sharing.
- Store signing and download events with actor, timestamp, document hash, and provider identifiers.

## MVP Plan

Support a small library of reviewed templates, guided answers, preview, and DOCX/PDF export. Defer broad legal coverage, automated legal advice, and e-signatures until template versioning is auditable.

The MVP is complete when a user can generate a reproducible document, review its inputs, and retrieve the exact prior version later.

1. Add templates, questionnaires, clause conditions, and previews.
2. Implement versioning, exports, approvals, and secure sharing.
3. Add signatures, retention rules, audit logs, and tests.

## Important Tests

- Test incomplete answers, conditional clauses, template revisions, and failed document conversion.
- Verify generated versions, signing requests, and downloads remain reproducible and authorized.

- Generated documents reflect answers without dropping required clauses.
- Template changes do not alter previously generated documents.
- Access and download events are recorded and permissions are enforced.
