# Schema

## Core Tables
1. users – Recruiter and interviewer accounts.
2. job_openings – Job descriptions and archive status.
3. candidates – Candidate names and email addresses.
4. applications – Application details, stage and soft-delete status.
5. application_assignments – Interviewer-to-application mapping.
6. application_events – Immutable application history.
7. feedback – Interviewer feedback.
8. interviews – Scheduled interviews and status.
9. alert_dismissals – Stalled alert dismissal records.
10. auth_sessions – Login session tracking.

## Relationships
- One job opening has multiple applications.
- One candidate can have multiple applications.
- Applications and interviewers have a many-to-many relationship.
- Applications have multiple history events.
- Applications can have multiple interviews and feedback records.
- Users can have multiple authentication sessions.

## Constraints
- Primary and foreign keys.
- Unique email indexes using case-insensitive matching.
- Application stage and rejection validation.
- Unique interviewer assignment per application.
- Database triggers protect application history and feedback from modification or deletion.

## Indexing
Indexes support application filtering, job status, assignments, interview scheduling and history retrieval.

## Scaling Considerations
- Optimise frequently executed dashboard queries.
- Introduce caching for reporting.
- Add further indexes based on query analysis.
- Consider background processing for notifications.