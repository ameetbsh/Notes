# Cybersecurity Training Platform

A security-awareness platform for assigning lessons, running simulations, and measuring organizational readiness.

## Core Features

- Courses, modules, quizzes, learning paths, and completion tracking.
- Phishing simulations with safe landing pages and reporting workflows.
- Team campaigns, reminders, certificates, and manager dashboards.
- Question banks, localization, accessibility, and audit exports.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Jobs:** Redis-backed campaign and notification workers
- **Storage:** Object storage for course media

## Suggested API

- `GET /api/courses`
- `POST /api/courses`
- `POST /api/courses/{id}/publish`
- `POST /api/assignments`
- `GET /api/learners/me/progress`
- `POST /api/quizzes/{id}/attempts`
- `POST /api/simulation-campaigns`
- `GET /api/reports/training?campaignId={campaignId}`
- `POST /api/simulation-events`

Keep answer keys and simulation endpoints separate from learner routes, and return campaign progress without exposing individual employee details unnecessarily.

## Suggested Data Model

- `Organizations(Id, Name, Status, CreatedAt)`
- `Users(Id, OrganizationId, Email, Name, Role, Status)`
- `Courses(Id, OrganizationId, Title, Version, Status, PublishedAt)`
- `Modules(Id, CourseId, Title, SortOrder, ContentKey)`
- `Quizzes(Id, ModuleId, PassingScore, Version)`
- `QuizQuestions(Id, QuizId, Prompt, AnswerHash, SortOrder)`
- `Assignments(Id, OrganizationId, CourseId, UserId, DueAt, Status)`
- `Attempts(Id, AssignmentId, QuizId, Score, StartedAt, CompletedAt)`
- `SimulationCampaigns(Id, OrganizationId, Name, StartsAt, EndsAt, Status)`
- `SimulationEvents(Id, CampaignId, UserId, EventType, OccurredAt)`

Keep answer keys and simulation telemetry separate from learner-visible content and preserve course versions for reporting.

## Implementation Details

- Treat course content, assignments, attempts, and completion certificates as immutable audit inputs.
- Keep simulations isolated from real credentials and store only safe interaction telemetry.
- Schedule campaigns through retryable jobs with time-zone-aware reminders and opt-out controls.

## MVP Plan

Ship courses, quizzes, assignments, completion tracking, and safe simulations first. Defer adaptive learning, broad content marketplaces, and advanced risk scoring until learner results are tamper-resistant.

The MVP is complete when an administrator can assign training, a learner can complete it, and reports match immutable attempts.

1. Add organizations, learners, courses, quizzes, and progress tracking.
2. Implement campaigns, simulations, reminders, and reporting.
3. Add content management, certificates, SSO, and tests.

## Important Tests

- Test expired assignments, retakes, incomplete quizzes, and inaccessible course media.
- Verify simulation links never accept credentials and campaign retries do not duplicate results.

- Simulation links never collect real credentials or sensitive data.
- Learners cannot alter completion or quiz results.
- Organization reports exclude users outside the manager’s scope.
