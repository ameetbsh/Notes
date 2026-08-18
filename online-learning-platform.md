# Online Learning Platform with Quizzes

A course platform for publishing lessons, tracking learner progress, delivering quizzes, and issuing certificates.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server
- **Fast state:** Redis for progress caching, sessions, and quiz attempt locks
- **Contracts:** JSON

## Core Features

1. Instructor course, section, lesson, and enrollment management.
2. Video, article, download, and assignment lessons.
3. Timed quizzes with question banks, attempts, scoring, and feedback.
4. Progress tracking, bookmarks, completion rules, and certificates.
5. Search, categories, reviews, and learner dashboards.
6. Instructor analytics for enrollment, completion, and quiz performance.

## Suggested API

- `GET /api/courses`
- `POST /api/courses`
- `POST /api/courses/{id}/enroll`
- `POST /api/lessons/{id}/progress`
- `POST /api/quizzes/{id}/attempts`
- `GET /api/learners/me/progress`
- `GET /api/courses/{id}/analytics`

## API Design Notes

- Add `POST /api/courses/{id}/enroll`, `POST /api/lessons/{id}/complete`, `POST /api/quizzes/{id}/attempts`, and `GET /api/learners/me/progress`.
- Return course and assessment version identifiers with progress and reject duplicate submissions by attempt key.
- Separate learner, instructor, and administrator scopes for grades, certificates, content, and exports.

## SQL Server Model

- `Courses(Id, InstructorId, Title, Description, Status, PublishedAt)`
- `Sections(Id, CourseId, Title, Position)`
- `Lessons(Id, SectionId, Type, Title, ContentJson, Position)`
- `Enrollments(UserId, CourseId, EnrolledAt, CompletedAt)`
- `LessonProgress(UserId, LessonId, PercentComplete, CompletedAt, UpdatedAt)`
- `Quizzes(Id, LessonId, TimeLimitSeconds, PassingScore)`
- `QuizQuestions(Id, QuizId, Prompt, OptionsJson, CorrectAnswerJson, Points)`
- `QuizAttempts(Id, QuizId, UserId, Score, StartedAt, SubmittedAt)`

## Data Model Notes

- Version courses and assessments so learner progress remains tied to the content that was completed.
- Enforce one active enrollment and one accepted attempt policy per learner and assessment.
- Keep progress projections rebuildable from lesson completions and validated assessment submissions.

## Redis Usage

- Cache course catalogs and learner dashboard summaries.
- Store short-lived quiz attempt state and enforce one active attempt.
- Cache lesson progress for frequent writes before durable persistence.
- Queue certificate generation and notification jobs.

## Implementation Details

- Separate course content, learner progress, and assessment attempts so revisions preserve history.
- Make quiz submissions idempotent and calculate grades from server-side answer keys.
- Use background jobs for reminders, certificates, and media processing with retry visibility.

## MVP Plan

Start with instructor-created courses, learner enrollment, progress, and one quiz type. Defer live classrooms, certificates, recommendations, and complex grading until the course and learner loops are stable.

The MVP is complete when a learner can enroll, resume a lesson, submit an assessment, and see accurate progress from another device.

1. Build course authoring, publishing, and enrollment.
2. Add lesson rendering and progress tracking.
3. Implement quiz attempts, scoring, and answer validation.
4. Add learner and instructor dashboards.
5. Add certificates, search, authorization, and integration tests.

## Important Test Cases

- Test enrollment limits, course revisions, interrupted media, duplicate submissions, and grading retries.
- Verify instructor and learner permissions across progress, assessments, certificates, and exports.

- Test course revisions, resumed sessions, duplicate submissions, time limits, and unanswered quizzes.
- Verify progress and certificates are awarded only from server-validated completion records.

- Learners cannot access unpublished or unenrolled course content.
- Quiz answers are scored server-side and cannot be changed after submission.
- Repeated progress updates are idempotent.
- Course completion requires all configured lessons and passing quizzes.

## Future Extensions

- Subscriptions, live classes, discussion forums, recommendations, accessibility audits, and mobile APIs.
