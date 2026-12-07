# DayFlow (TaskFlow Pro)

DayFlow is a full-stack team task management app: organizations, projects, sprints and work items, with board, list, timeline and calendar views. It has a React + TypeScript frontend and a Node.js/Express + TypeORM backend on PostgreSQL.

## Features

- **Organizations & members**: onboarding, member invitations by email, organization roles (Admin / Manager / Teammate)
- **Projects**: public/private visibility, project roles (Admin / Lead / Member)
- **Work items**: assignees, attachments, subtasks, dependencies, recurring tasks
- **Sprints** and a project **dashboard**
- **Views**: board, list, timeline and calendar; "My tasks" page
- **Auth**: JWT access tokens + HTTP-only cookies, session tracking

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Lucide icons |
| Backend | Node.js, Express 5, TypeORM, Joi validation, Nodemailer |
| Database | PostgreSQL |
| Tooling | pnpm, oxlint, tsx / node test runner |

## Project structure

```
backend/
  controllers/  routes/  services/  middleware/  validations/
  entities/     TypeORM entities
  migrations/   database migrations
  seed.ts       demo data
frontend/
  src/features/ auth, home, my-tasks, onboarding, project, projects, settings
  src/components, src/services (API client), src/domain, src/state
  tests/        unit tests
```

## Getting started

### Prerequisites
- Node.js 20+
- pnpm (`npm install -g pnpm`)
- PostgreSQL

### Backend

Create `backend/.env`:

```env
NODE_ENV=development
HOST=127.0.0.1
PORT=3000

DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=your_password
DB_NAME=taskflow
DB_SYNCHRONIZE=false
DB_LOGGING=false

ACCESS_TOKEN_SECRET=a_long_random_string_at_least_32_chars
CORS_ORIGINS=http://localhost:5173
FRONTEND_URL=http://localhost:5173

# Optional: email invitations
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
SMTP_FROM=
```

Then:

```bash
cd backend
pnpm install
npx typeorm-ts-node-commonjs migration:run -d config/data.source.ts
pnpm seed        # optional demo data
pnpm dev         # http://127.0.0.1:3000
```

### Frontend

```bash
cd frontend
pnpm install
pnpm dev         # http://localhost:5173
```

### Useful scripts

| Command | Where | Description |
|---|---|---|
| `pnpm typecheck` | both | TypeScript check |
| `pnpm test` | both | Run tests |
| `pnpm lint` | frontend | Lint with oxlint |
| `pnpm build` | both | Production build |

## More documentation

- [Integration report](INTEGRATION_REPORT.md)
- [Frontend codebase study guides](frontend/docs/codebase-study/README_FIRST.md)
