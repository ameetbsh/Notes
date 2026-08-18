# Classroom Attendance Tracker

A school and training tool for recording attendance, lateness, absences, and follow-up actions.

## Core Features

- Courses, class sections, rosters, terms, rooms, and instructors.
- Fast attendance marking with present, late, absent, and excused states.
- Student self-check-in with controlled codes or QR tokens.
- Notifications, absence reasons, reports, exports, and audit history.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Database:** SQL Server
- **Cache:** Redis for short-lived check-in sessions

## Suggested API

- `GET /api/sections/{id}/roster`
- `POST /api/class-meetings`
- `GET /api/class-meetings/{id}/attendance`
- `PUT /api/class-meetings/{id}/attendance/{studentId}`
- `POST /api/class-meetings/{id}/check-in`
- `POST /api/attendance/{id}/excuse`
- `GET /api/reports/attendance?sectionId={sectionId}`
- `POST /api/attendance/{id}/corrections`

Use a short-lived check-in token and enforce the class meeting’s time window and student enrollment on every check-in.

## Suggested Data Model

- `Organizations(Id, Name, Status)`
- `Users(Id, OrganizationId, Name, Email, Role, Status)`
- `Courses(Id, OrganizationId, Code, Name, Term, Status)`
- `Sections(Id, CourseId, InstructorId, Room, TimeZone, Status)`
- `Enrollments(Id, SectionId, StudentId, Status, EnrolledAt)`
- `ClassMeetings(Id, SectionId, StartsAt, EndsAt, AttendanceWindowEndsAt, Status)`
- `AttendanceRecords(Id, ClassMeetingId, StudentId, State, MarkedBy, MarkedAt, Reason)`
- `CheckInTokens(Id, ClassMeetingId, TokenHash, ExpiresAt, RevokedAt)`

Use a unique constraint on each meeting and student pair; keep edits as audit events rather than replacing the original attendance decision.

## Implementation Details

- Define attendance windows and late thresholds per class meeting and time zone.
- Require reasons and authorization for edits after a meeting is finalized.
- Export aggregate reports by default and restrict personally identifiable attendance details.

## MVP Plan

Begin with instructors, rosters, class meetings, manual marking, and basic reports. Add self-check-in and automated notifications only after correction permissions and time windows are settled.

The MVP is complete when an instructor can finalize attendance, a permitted student can view their own record, and edits remain auditable.

1. Add courses, rosters, class meetings, and instructor attendance views.
2. Implement controlled self-check-in and absence workflows.
3. Add reports, notifications, permissions, and tests.

## Important Tests

- Test class-window boundaries, duplicate check-ins, late thresholds, and finalized-record edits.
- Verify exports and reports cannot reveal students outside the viewer’s authorized scope.

- Students can check in only for the correct class and time window.
- Attendance edits require authorization and preserve prior values.
- Reports exclude students and classes outside the viewer’s scope.
