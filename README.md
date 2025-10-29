# Wedding Studio Shop
This repository contains a simple wedding studio e-commerce/demo application composed of:

This README documents the project synopsis, architecture, developer workflows (PowerShell-friendly), important files and conventions, and suggested future improvements.

## Quick synopsis

Wedding Studio Shop is a two-tier web application that lets users browse photography/videography packages, register/login, create bookings and orders. The backend provides REST APIs, persistence (MySQL + JPA), Flyway-based migrations, and JWT-based security. The frontend is a Vite React app that consumes the backend APIs.

## Architecture & data flow (big picture)

- Frontend (React/Vite): Single-page application that calls backend REST endpoints.
- Backend (Spring Boot): Exposes controllers under `com.example.stud_back.controller` which call services in `service/` and repositories in `repository/` (Spring Data JPA). Entities live under `entity/` and DTOs under `dto/`.
- Persistence: MySQL database. Flyway migrations live in `src/main/resources/db/migration` and are applied automatically on startup.
- Auth: JWT tokens (see `io.jsonwebtoken:jjwt` dependency and `security/` package).
- Containerization: `docker-compose.yml` defines `db` (mysql:8.0) and `backend` services. The backend image is built from `backend/stud-back/stud-back`.

Typical request flow:
1. User interacts with the React frontend.
2. Frontend issues HTTP requests (fetch/axios) to backend endpoints (port 8080 in docker-compose).
3. Backend controllers validate requests, call services, and persist via repositories.
4. Flyway ensures database schema is present before the app starts (migrations in resources).

## Important files & folders

- `docker-compose.yml` — local dev composition for `db` and `backend` (root of repo).
- `backend/stud-back/stud-back/pom.xml` — Maven build and dependencies.
- `backend/stud-back/stud-back/src/main/resources/application.properties` — DB connection, Flyway, and Spring settings.
- `backend/stud-back/stud-back/src/main/resources/db/migration` — Flyway migration scripts (e.g. `V1__init.sql`).
- `backend/stud-back/stud-back/src/main/java/com/example/stud_back/controller` — REST controllers.
- `backend/stud-back/stud-back/src/main/java/com/example/stud_back/service` — Business logic.
- `backend/stud-back/stud-back/src/main/java/com/example/stud_back/repository` — Spring Data repositories.
- `frontend/` — React + Vite app. Entry: `frontend/src/main.jsx` and pages under `frontend/src/pages/`.

## Configuration (default local values)

These values are configured in `application.properties` and `docker-compose.yml` for local development.

- Database: `weddingdb`
- DB user: `weddinguser`
- DB password: `weddingpass`
- Backend port: `8080`

When running Docker Compose the backend is configured to connect to the `db` hostname (service name). If you run backend locally (not via Docker), point the datasource to `jdbc:mysql://localhost:3306/weddingdb` and ensure credentials match.

## Development workflows

Below are the most common developer tasks and commands. These are written for Windows PowerShell (default shell) but equivalent Unix commands are also noted.

1) Run full stack (Docker Compose, recommended for first-time setup)

```powershell
# from repository root
docker-compose up --build
```

This starts MySQL and builds/runs the backend. The frontend can be run separately in dev mode (next step), or you can build and serve a production frontend if desired.

2) Run frontend in development mode

```powershell
cd frontend
npm install
npm run dev
```

Open the Vite dev URL printed in the console (usually http://localhost:5173).

3) Run backend locally (without Docker)

Using the bundled Maven wrapper on Windows:

```powershell
cd backend\stud-back\stud-back
./mvnw.cmd spring-boot:run
```

Or on macOS/Linux:

```bash
./mvnw spring-boot:run
```

When running locally, make sure the MySQL instance is reachable (docker-compose `db` or a local MySQL) and `application.properties` environment variables are set appropriately.

4) Build backend JAR

```powershell
cd backend\stud-back\stud-back
./mvnw.cmd -DskipTests package
# resulting JAR under target/
```

5) Running tests

Backend tests use Spring Boot's test framework. Run with:

```powershell
cd backend\stud-back\stud-back
./mvnw.cmd test
```

Frontend linting

```powershell
cd frontend
npm run lint
```

## Database migrations

Flyway is enabled and looks at `classpath:db/migration` (see `application.properties`). Add new migrations there as `V{n}__description.sql`. Migrations are applied at backend startup.

## Conventions & code patterns

- Package layout follows standard Spring Boot layout under `com.example.stud_back` with `controller`, `service`, `repository`, `entity`, `dto`, and `security` subpackages.
- Repositories are Spring Data JPA interfaces. Services contain business logic and are injected into controllers.
- DTOs are used to shape API payloads — check `dto/` for examples.
- Security: JWT support present via `jjwt` dependency. Authentication and filter configuration live under `security/`.

Examples to look at when implementing features:
- Create a new REST endpoint: add controller in `controller/`, service in `service/`, repository method in `repository/`, and entity mapping in `entity/`.
- Add DB schema change: create a Flyway migration under `src/main/resources/db/migration/Vn__*.sql` and run the backend to apply.

## Debugging tips

- If the backend fails to start, inspect logs for Flyway and Datasource errors (common: DB not reachable, duplicate migration, or permission denied).
- When using Docker Compose, the backend connects to the DB at hostname `db`. When running locally, change the JDBC URL to `localhost` or run MySQL container with port mapped (docker-compose does that by default: `3306:3306`).

## CI / Production notes

- There is no CI config in this repository by default. For production, build the backend with Maven (`package`), build the frontend (`npm run build`) and serve the static files from a CDN or the backend (create a production Dockerfile for the frontend if needed).

## Future improvements / roadmap

- Add automated tests for frontend pages and API contract tests.
- Add CI (GitHub Actions) to run maven tests and frontend lint/build on pull requests.
- Add a production-ready Dockerfile for the frontend and multi-stage builds.
- Replace hard-coded DB credentials with environment-managed secrets (e.g., GitHub Actions secrets or Docker secrets) and document how to override them for local dev.
- Add OpenAPI / Swagger documentation for the REST APIs.

## Troubleshooting common issues

- Port conflicts: backend defaults to 8080 and MySQL to 3306. Stop other services or change ports in `docker-compose.yml`.
- Flyway migration failures: inspect SQL in `src/main/resources/db/migration` and check the `flyway_schema_history` table.

## Where to start reading code

1. Backend main: `backend/stud-back/stud-back/src/main/java/com/example/stud_back/StudBackApplication.java`
2. Database migrations: `backend/stud-back/stud-back/src/main/resources/db/migration`
3. REST controllers: `backend/stud-back/stud-back/src/main/java/com/example/stud_back/controller`
4. Frontend entry and pages: `frontend/src/main.jsx`, `frontend/src/pages/`

---

If you'd like, I can also:

- Create a `.github/workflows/ci.yml` skeleton for running backend tests and frontend lint on PRs.
- Add a `.env.example` with the environment variables used by the backend and docker-compose.

Please tell me which of those you'd like next or any details you'd like emphasized in the README.
