# Technical Decisions

## 1. PostgreSQL with Raw SQL
Chose PostgreSQL and pg instead of Prisma to maintain direct control over SQL queries and database operations.

## 2. Modular Monolith
Chose a modular Express backend instead of microservices to reduce deployment and maintenance complexity.

## 3. Soft Deletion
Applications use deleted_at rather than permanent deletion to preserve historical records.

## 4. HTTP-only Cookie Authentication
Used JWT with HTTP-only cookies and PostgreSQL session tracking to improve authentication security and support session revocation.

## 5. Immutable Application History
Used application_events with database triggers to prevent historical records from being modified or deleted.

## 6. Server-side Pagination
Implemented database-level pagination, filtering and sorting to avoid loading the entire application dataset into the frontend.

## Trade-offs
The modular monolith is simpler to operate but may require additional optimisation as application traffic and data volume grow.