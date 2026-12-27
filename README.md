# GatiGrid HRMS

A human resource management system for running a workforce: employees, attendance, leave, departments, projects, tickets and company settings, with role-based dashboards for admins, HR, managers and employees.

## Repository layout

```
gatigrid/
└── code/
    ├── backend/         NestJS API with Prisma and PostgreSQL
    └── frontend/        React single-page app (Vite)
```

## Features

- **Authentication**: JWT access and refresh tokens, email verification, password reset, rate limiting
- **Roles**: Super Admin, Admin, HR, Manager, Employee
- **Employees**: invitations, onboarding, profiles, departments
- **Attendance**: session-based tracking (work, break, lunch) with several check-ins per day
- **Leave**: configurable policies, approval workflows, balances, a leave calendar
- **Holidays**: company calendar with bulk import
- **Projects and tickets**: daily project updates, internal issue tracking
- **Reporting**: role-based dashboards, CSV import and export, audit log
- **Email**: notifications through SMTP

## Tech stack

| Layer | Technology |
| --- | --- |
| Backend | NestJS 11, TypeScript, Prisma 5, PostgreSQL, Passport JWT, Swagger, Nodemailer |
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui, TanStack Query, React Hook Form, Framer Motion |

## Prerequisites

- Node.js 18 or newer and npm
- PostgreSQL 12 or newer
- An SMTP account for email (Gmail with an app password works for testing)

## Setup

### 1. Database

```bash
createdb hrms        # or create it from psql
```

### 2. Backend

```bash
cd code/backend
npm install
cp .env.example .env     # set DATABASE_URL, the JWT secrets and the SMTP values
npx prisma migrate dev   # creates the tables
npx prisma generate
npm run start:dev        # http://localhost:3000
```

Swagger API docs: http://localhost:3000/api/docs

### 3. Frontend

```bash
cd code/frontend
npm install
cp .env.example .env
npm run dev              # http://localhost:8080
```

### 4. First login

There is no seeded account. Open the app and use the company registration flow to create your company and its first admin, then invite everyone else from the Employees page.

## Environment variables

Full examples: [`code/backend/.env.example`](code/backend/.env.example) and [`code/frontend/.env.example`](code/frontend/.env.example).

### Backend

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `PORT` | API port (default `3000`) |
| `JWT_SECRET`, `JWT_REFRESH_SECRET` | Token signing secrets. Use long random values. |
| `JWT_ACCESS_EXPIRES_IN`, `JWT_REFRESH_EXPIRES_IN` | Token lifetimes, for example `15m` and `3d` |
| `ENCRYPTION_KEY` | Encrypts stored integration credentials. Set it in production. |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM` | Outgoing email |
| `FRONTEND_URL` | Allowed CORS origins and link base, comma-separated |
| `BCRYPT_ROUNDS` | Password hashing cost |
| `RATE_LIMIT_MAX`, `RATE_LIMIT_WINDOW` | Limits on sensitive endpoints |

### Frontend

| Variable | Purpose |
| --- | --- |
| `VITE_API_BASE_URL` | Backend URL, for example `http://localhost:3000` |

## Scripts

Backend (`code/backend`):

| Command | Purpose |
| --- | --- |
| `npm run start:dev` | Watch mode |
| `npm run build`, `npm run start:prod` | Production build and run |
| `npm test`, `npm run test:e2e` | Unit and end-to-end tests |
| `npm run lint` | ESLint |

Frontend (`code/frontend`):

| Command | Purpose |
| --- | --- |
| `npm run dev` | Dev server |
| `npm run build`, `npm run preview` | Production build and preview |
| `npm run lint` | ESLint |

## Deployment

- Build the API with `npm run build`, run `npx prisma migrate deploy` against the production database, then `npm run start:prod`.
- Build the frontend with `npm run build` and serve `dist/` from any static host. Set `VITE_API_BASE_URL` at build time and add the site's URL to `FRONTEND_URL` on the backend.
- Use strong secrets, HTTPS, and a managed PostgreSQL instance.

## Credits

Includes contributions from Sourav and Sumit Ranot.
