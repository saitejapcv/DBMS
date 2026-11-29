# Student Result and Transcript System

A web application for managing university academic results from course setup through transcript generation. It combines a FastAPI backend, PostgreSQL database, and a lightweight browser interface.

The system supports three roles:

- **Administrators** manage users, departments, subjects, assignments, grade scales, and result publication.
- **Professors** manage their teaching assignments, enrollments, evaluation components, and marks.
- **Students** view their profile, enrolled subjects, published marks, transcripts, CGPA/SGPA, backlogs, and revaluation status.

The database also enforces important rules—such as valid mark ranges, evaluation weightage, professor authorization, and locking published grades—so those rules are not dependent on the browser UI.

## Run the complete application with Docker

Prerequisites: Docker Desktop (or Docker Engine with Compose).

```bash
cp .env.example .env
docker compose up --build
```

Then open [http://localhost:8000](http://localhost:8000) for the portal, or [http://localhost:8000/docs](http://localhost:8000/docs) for interactive API documentation. On its first start, Docker creates the PostgreSQL database and runs all migrations and development seed data automatically.

The development administrator is `admin` with password `admin123`. This account and the seeded database password are for local development only; change them before using the application anywhere else.

To stop the stack:

```bash
docker compose down
```

To remove the database and initialize it again from the migrations:

```bash
docker compose down -v
docker compose up --build
```

## Run the API locally

Prerequisites: Python 3.14, [uv](https://docs.astral.sh/uv/), and PostgreSQL 17 (or Docker for PostgreSQL).

Start only the database, then create local configuration and install dependencies:

```bash
cp .env.example .env
docker compose up -d db
cd student-result-system/backend
cp .env.example .env
uv sync
```

If you use the Docker database, the backend `.env.example` already points to it. Copy that file to `.env`, use the same JWT secret as the root `.env`, and start the API:

```bash
uv run uvicorn app.main:app --reload
```

The API listens at `http://127.0.0.1:8000`.

## Typical workflow

1. Sign in at `/` as an administrator, professor, or student.
2. An administrator creates the academic structure: departments, subjects, users, assignments, and grade scales.
3. A professor enrolls students, defines evaluation components, and submits marks.
4. An administrator reviews and publishes the results.
5. Students view their published component marks, transcript, CGPA/SGPA, backlogs, and revaluation options.

Results remain hidden from students until they are published. Published grades are protected by database rules, which prevents accidental changes after publication.

## Tests

With the database running and `student-result-system/backend/.env` configured:

```bash
cd student-result-system/backend
uv run pytest -q
```

The user-route tests use transactions and roll them back after each test.

## Project layout

```text
student-result-system/
├── backend/                 FastAPI application, UI, tests, and dependency lockfile
│   ├── app/routes/          HTTP endpoints
│   ├── app/services/        Business logic and authentication
│   ├── app/repositories/    PostgreSQL queries
│   └── app/static/          Plain HTML/CSS/JavaScript frontend assets
└── database/
    ├── migrations/          Schema, authorization, RLS, academic, result, seed, and index SQL
    └── docker-init/         Docker-only app-user and development-admin initialization
```

## Configuration

Neither `.env` file is committed. Use the matching `.env.example` as a template.

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string used by FastAPI (local backend only) |
| `ADMIN_USER_ID` | Database ID used for the administrator connection; Docker initialization sets this to `5` |
| `JWT_SECRET_KEY` | Required secret for signing access tokens |
| `JWT_ALGORITHM` | Token algorithm; defaults to `HS256` |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | Token lifetime; defaults to `30` |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | PostgreSQL container configuration |
| `APP_DB_PASSWORD` | Password assigned to the limited `app_user` role |

## API overview

- `POST /auth/login` obtains a bearer token.
- `GET /users/me` returns the signed-in user.
- `/departments`, `/students`, `/professors`, `/subjects`, and `/users` manage the core academic and user records.
- `/assignments` manages teaching assignments, enrollments, evaluation components, and marks.
- `/results` calculates transcripts and CGPA/SGPA, manages grade scales, publishes results, and handles backlogs and revaluation.
- `GET /health` returns a simple health response.

The browser portal includes Teaching Assignments, Enrollments, Marks, Grade Scale, Transcript, and Revaluation pages. Access to each page is based on the signed-in user's role.

For API calls, first send `POST /auth/login`, then include the returned token as `Authorization: Bearer <token>`. The `/docs` page shows every endpoint's required fields, permissions, and response format.

## Security note

This repository includes a local development database password and a known development administrator so the Docker stack can run immediately. They are not production credentials. For any deployment, use a secret manager or protected environment variables, generate a new JWT secret, remove the development seed, and review the database role/RLS model before exposing the service.
