
# Submission

## Links

- **GitHub repository:** 
https://github.com/shailja-07/hireflow-backend
https://github.com/shailja-07/hireflow-frontend


DOCS:
https://github.com/shailja-07/hireflow-docs/

- **Live application:** 
https://hireflow-frontend-tau.vercel.app/

## Notes for the reviewer

- Frontend is deployed on Vercel.
- Backend is deployed on Render.
- PostgreSQL database is hosted on Supabase.
- Render may sleep after inactivity, so the first API request may take some time to respond.
- Demo accounts are provided below for testing recruiter and interviewer functionality.

## Demo Credentials

| Role | Email | Password |
|---|---|---|
| Recruiter | recruiter@hireflow.demo | Demo@12345 |
| Interviewer | interviewer1@hireflow.demo | Demo@12345 |

## Stack

| Layer | What you used | Why |
|---|---|---|
| Frontend | React 19, Vite, React Router, Axios, Tailwind CSS, Recharts | Component-based UI, routing, API integration and data visualisation |
| Backend | Node.js, Express 5, JWT, bcryptjs | REST APIs, authentication and role-based access control |
| Database | PostgreSQL, pg, Raw SQL | Relational data management and control over database queries |
| Hosting | Vercel, Render, Supabase | Separate frontend, backend and database deployment |

## Goal Checklist

| # | Goal | Status | Notes |
|---|---|---|---|
| 1 | Authentication and role-based access | Done | Recruiter and interviewer authentication |
| 2 | Job opening management | Done | Create, update, archive and restore jobs |
| 3 | Application management | Done | CRUD operations and soft deletion |
| 4 | Recruitment pipeline | Done | Stage advancement, rejection and reinstatement |
| 5 | Interviewer assignment | Done | Multiple interviewers can be assigned to an application |
| 6 | Search, filtering, sorting and pagination | Done | Server-side implementation |
| 7 | Bulk actions and CSV export | Partial | Bulk actions implemented; CSV export has limitations |
| 8 | Dashboard and analytics | Done | Recruitment metrics and charts |
| 9 | Application history | Done | Application events and history tracking |
| 10 | Stalled application alerts | Done | Alerts for applications remaining in the same stage for more than 10 days |

## How much time did you actually spend?

More than the initial 12-hour estimate. Additional time was spent on backend development, frontend integration, debugging, database migrations and deployment.

## What would you do next, with another 12 hours?

1. Implement comprehensive automated testing.
2. Improve error handling and input validation.
3. Optimise dashboard queries and database performance.
4. Implement organisation-level access control and admin account management.
5. Improve application security and deployment monitoring.
6. Enhance documentation and API testing.

## What are you least happy with in this codebase, and why?

The main area I would improve is automated testing and maintainability.

Although the core recruitment workflow is implemented, more unit and integration tests are needed to cover different user roles, pipeline transitions, database operations and API edge cases.

I would also improve the separation of complex business logic and optimise dashboard queries as the application scales.
