# Healthcare Appointment Booking System

A scheduling platform for patients, providers, clinics, availability, reminders, and visit records.

## Core Features

- Provider profiles, specialties, locations, services, and availability.
- Patient search, appointment booking, rescheduling, and cancellation.
- Waitlists, reminders, intake forms, and telehealth links.
- Staff calendars, permissions, audit logs, and reporting.

## Tech Stack

- **Backend:** C# with ASP.NET Core Web API
- **Frontend:** HTML, CSS, jQuery
- **Persistence:** SQL Server and Redis
- **Notifications:** Email and SMS provider abstractions

## Suggested API

- `GET /api/providers?specialty={specialty}&location={location}`
- `GET /api/provider-services/{id}/availability`
- `POST /api/appointments/holds`
- `POST /api/appointments`
- `POST /api/appointments/{id}/reschedule`
- `POST /api/appointments/{id}/cancel`
- `POST /api/waitlist-entries`
- `POST /api/appointments/{id}/intake`
- `GET /api/patients/me/appointments`

Use a short-lived hold before booking and return the clinic time zone with every availability and appointment response.

## Suggested Data Model

- `Patients(Id, UserId, DateOfBirth, ContactPreferences, Status, CreatedAt)`
- `Providers(Id, UserId, Specialty, LicenseNumber, Status)`
- `Clinics(Id, OrganizationId, Name, Address, TimeZone, Status)`
- `ProviderServices(Id, ProviderId, ClinicId, ServiceType, DurationMinutes, Price)`
- `AvailabilitySlots(Id, ProviderServiceId, StartsAt, EndsAt, Status)`
- `Appointments(Id, AvailabilitySlotId, PatientId, Status, CancellationReason, BookedAt)`
- `WaitlistEntries(Id, PatientId, ProviderServiceId, PreferredFrom, PreferredTo, Status)`
- `ReminderDeliveries(Id, AppointmentId, Channel, ScheduledAt, SentAt, Status)`
- `AuditEvents(Id, OrganizationId, ActorId, EventType, TargetId, CreatedAt)`

Store clinic time zones with availability and reserve a slot transactionally before creating an appointment.

## Implementation Details

- Reserve slots transactionally and use a short hold state during payment or intake completion.
- Store appointment times with an explicit clinic time zone and preserve audit history for changes.
- Queue reminders with cancellation checks so withdrawn appointments do not trigger messages.

## MVP Plan

Start with one clinic, provider availability, patient booking, cancellation, and reminders. Defer insurance, payments, telehealth, and clinical records until scheduling correctness and privacy controls are proven.

The MVP is complete when a patient can book one valid slot, receive a reminder, reschedule safely, and see no other patient’s information.

1. Add patient, provider, clinic, and availability management.
2. Implement conflict-free booking, cancellation, and reminders.
3. Add intake forms, waitlists, audit logging, and tests.

## Important Tests

- Test adjacent-slot races, cancellation cutoffs, provider time zones, and unavailable providers.
- Verify reminder retries cannot contact a patient after cancellation or reveal another patient’s data.

- Concurrent requests cannot book the same slot twice.
- Patient data is visible only to authorized staff and the patient.
- Appointment reminders are not sent after cancellation.
- Times are stored and displayed with explicit time zones.
