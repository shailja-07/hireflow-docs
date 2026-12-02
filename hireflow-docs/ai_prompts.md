
# AI Prompts

AI tools were used throughout HireFlow development for architecture planning, code generation, debugging, database design and deployment assistance.

## 1. Project Architecture and Setup

**Prompt:**

"Help me build a full-stack Recruitment Management System using React, Vite, Node.js, Express and PostgreSQL. Use a modular monolithic architecture and raw SQL with the pg library. Do not change the technology stack."

**AI Output:**
- Suggested project structure.
- Backend and frontend setup.
- API architecture and database design.

**My Contribution:**
Reviewed the architecture and adjusted the implementation to match the assignment requirements.

## 2. Database Design

**Prompt:**

"Design a PostgreSQL database schema for a recruitment management system supporting recruiters, interviewers, job openings, applications, interview assignments, feedback and application history."

**AI Output:**
- Suggested relational tables.
- Primary and foreign key relationships.
- SQL migration structure.

**My Contribution:**
Reviewed relationships, modified migrations and tested database operations.

## 3. Authentication and Authorization

**Prompt:**

"Implement authentication using Express, PostgreSQL, JWT and bcryptjs. Use HTTP-only cookies and role-based access control for recruiters and interviewers."

**AI Output:**
- Authentication APIs.
- Password hashing.
- Authentication middleware.
- Session management.

**My Contribution:**
Integrated authentication with the React frontend and tested access permissions for different roles.

## 4. Recruitment Pipeline

**Prompt:**

"Implement a recruitment pipeline with APPLIED, SCREENING, INTERVIEW, OFFER and HIRED stages. Allow only one-stage advancement, rejection and reinstatement. Maintain an immutable application history."

**AI Output:**
- Pipeline transition logic.
- Application history implementation.
- Backend validation suggestions.

**My Contribution:**
Reviewed transition rules and tested invalid transitions and application history behaviour.

## 5. React Frontend Development

**Prompt:**

"Build a React frontend for the recruitment management system with protected routes, recruiter and interviewer dashboards, job management, application management and interview scheduling. Integrate the frontend with Express APIs using Axios."

**AI Output:**
- React components and pages.
- API integration.
- Protected routing.
- Dashboard components.

**My Contribution:**
Integrated components, corrected imports and resolved frontend build and runtime errors.

## 6. Debugging and SQL Errors

**Prompt:**

"Analyse this PostgreSQL error and identify the cause. Suggest a corrected SQL query without changing the existing database architecture."

**AI Output:**
Suggested changes to the SQL query and database logic.

**What Went Wrong:**
One generated PL/pgSQL block contained an ambiguous `interviewer_id` reference because the variable and table column shared the same name.

**My Correction:**
Qualified column references and corrected the SQL condition before executing it again.

## 7. Deployment and Production Debugging

**Prompt:**

"Help deploy a React frontend on Vercel, an Express backend on Render and PostgreSQL on Supabase. Explain environment variable configuration, database migrations and production API connectivity."

**AI Output:**
- Deployment configuration.
- Environment variable guidance.
- Migration commands.
- Production debugging suggestions.

**My Contribution:**
Configured deployment environments, executed migrations and resolved database connection and authentication issues.

## AI Limitations and Verification

AI-generated code was not accepted blindly.

- Reviewed generated code before integration.
- Tested database migrations and API endpoints.
- Corrected incorrect SQL suggestions.
- Resolved frontend integration and build errors.
- Verified deployed functionality.

## Overall Usage

AI acted as a development assistant rather than an autonomous developer. Architecture decisions, implementation review, debugging and final verification remained part of my development process.
