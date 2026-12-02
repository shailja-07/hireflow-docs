# Architecture

## Technology Stack
- Frontend: React 19, Vite, React Router, Axios, Tailwind CSS and Recharts.
- Backend: Node.js and Express 5.
- Database: PostgreSQL using raw SQL and pg.
- Authentication: JWT, bcryptjs and HTTP-only cookies.
- Deployment: Vercel, Render and Supabase.

## Architecture
HireFlow follows a modular monolithic architecture.

The frontend communicates with Express REST APIs. Backend routes use authentication and role-based middleware before controllers process requests. Services handle business logic and interact with PostgreSQL.

## Security
- Passwords are hashed using bcryptjs.
- Authentication uses HTTP-only cookies.
- Sessions are stored in PostgreSQL.
- Role-based access is enforced by backend middleware.
- Login attempts are rate-limited.
- SQL queries use parameterised values.

## Deliberately Not Built
- Public candidate portal.
- Automated email notifications.
- Resume parsing.
- Multi-organisation administration.
- Admin approval and account provisioning.