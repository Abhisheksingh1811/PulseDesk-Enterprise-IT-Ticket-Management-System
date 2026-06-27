# PulseDesk — Enterprise IT Ticket Management System

**PulseDesk** is an internal IT ticketing and service request management system built with **Spring Boot**, **Spring Security**, **PostgreSQL**, and a lightweight single-page UI served from the backend.

The project focuses on role-aware workflows, auditability, searchable ticket operations, and reporting APIs for enterprise IT support teams.

Built and maintained by **Abhishek Singh**.

## Repository

GitHub: `https://github.com/Abhisheksingh1811/PulseDesk-Enterprise-IT-Ticket-Management-System`

## Live App

This is currently a local-only demo.

## Features

- JWT-based authentication and role-based access control
- User roles: Requester, Engineer, and Admin
- Ticket creation and lifecycle management
- Engineer assignment and ticket ownership workflows
- Priority updates and status transitions
- Public/private ticket comments
- Searchable and paginated ticket listing
- Audit logging for important workflow changes
- Reporting APIs for engineer workload, requester activity, backlog aging, SLA buckets, and dashboard metrics
- Swagger/OpenAPI documentation
- Flyway-based database migrations
- Lightweight SPA served from `src/main/resources/static/`

## Tech Stack

- Java 21
- Spring Boot
- Spring Security
- JWT
- PostgreSQL
- Spring Data JPA
- Flyway
- Maven / Maven Wrapper
- Swagger / OpenAPI
- Docker

## Architecture

```text
Browser SPA
    |
    v
Spring Boot Application
    |
    |-- Controllers: REST APIs and role checks
    |-- Services: ticket workflow rules, reporting, audit logging
    |-- Repositories: persistence through Spring Data JPA
    |
    v
PostgreSQL Database
    |
    v
Flyway Migrations
```

## Business Rules

- Requesters can create tickets and close their own tickets.
- Engineers can work on tickets, move tickets out of `NEW`, update status, add comments, and close tickets.
- Admins can manage users, tickets, assignments, and operational workflows.
- Audit entries are created for important actions such as status changes, priority updates, assignments, comments, and ticket closure.

## Running Locally

### Prerequisites

- Java 21
- Docker Desktop
- Maven 3.8+ or the included Maven wrapper: `mvnw.cmd`

This project includes a Maven wrapper, so installing Maven globally is optional on Windows.

## Local Setup on Windows

### 1. Start PostgreSQL in Docker

This uses port `5434` on the laptop to avoid conflict with other local PostgreSQL containers.

```powershell
docker volume create pulsedesk-postgres-data

docker run -d `
  --name pulsedesk-postgres `
  -e POSTGRES_DB=ticketing `
  -e POSTGRES_USER=ticketing_user `
  -e POSTGRES_PASSWORD=ticketing_pass `
  -p 5434:5432 `
  -v pulsedesk-postgres-data:/var/lib/postgresql/data `
  postgres:17
```

Check that the container is running:

```powershell
docker ps
```

Expected port mapping:

```text
0.0.0.0:5434->5432/tcp
```

### 2. Run the Spring Boot App

From the project root:

```powershell
$env:SERVER_PORT="8090"
$env:PORT="8090"
$env:TZ="Asia/Kolkata"
$env:JAVA_TOOL_OPTIONS="-Duser.timezone=Asia/Kolkata"
$env:SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5434/ticketing"
$env:SPRING_DATASOURCE_USERNAME="ticketing_user"
$env:SPRING_DATASOURCE_PASSWORD="ticketing_pass"

.\mvnw.cmd spring-boot:run
```

Open:

```text
http://localhost:8090
```

Swagger UI:

```text
http://localhost:8090/swagger-ui/index.html
```

OpenAPI JSON:

```text
http://localhost:8090/v3/api-docs
```

## Local Setup on Linux/macOS

```bash
docker volume create pulsedesk-postgres-data

docker run -d \
  --name pulsedesk-postgres \
  -e POSTGRES_DB=ticketing \
  -e POSTGRES_USER=ticketing_user \
  -e POSTGRES_PASSWORD=ticketing_pass \
  -p 5434:5432 \
  -v pulsedesk-postgres-data:/var/lib/postgresql/data \
  postgres:17
```

```bash
SERVER_PORT=8090 \
PORT=8090 \
TZ=Asia/Kolkata \
JAVA_TOOL_OPTIONS="-Duser.timezone=Asia/Kolkata" \
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5434/ticketing \
SPRING_DATASOURCE_USERNAME=ticketing_user \
SPRING_DATASOURCE_PASSWORD=ticketing_pass \
./mvnw spring-boot:run
```

Open:

```text
http://localhost:8090
```

## Demo Accounts

The database is populated with demo users and sample ticket data through Flyway migrations on startup.

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `admin123` |
| Engineer | `engineer` | `engineer123` |
| Requester | `requester` | `requester123` |

Additional demo users such as `liam`, `noah`, `emma`, `carlos`, and `zara` use:

```text
admin123
```

To reapply sample data manually to an existing database, use:

```text
scripts/seed_test_data.sql
```

## API Documentation

Once the app is running:

- Swagger UI: `http://localhost:8090/swagger-ui/index.html`
- OpenAPI JSON: `http://localhost:8090/v3/api-docs`

## Authentication Example

Login:

```bash
curl -X POST http://localhost:8090/api/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"admin\",\"password\":\"admin123\"}"
```

Use the returned JWT token:

```bash
curl -H "Authorization: Bearer <token>" http://localhost:8090/api/tickets
```

## Tickets API Examples

List tickets with pagination, sorting, filtering, and search:

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8090/api/tickets?page=0&size=20&sort=createdAt,desc&search=printer"
```

Update ticket status:

```bash
curl -X PATCH http://localhost:8090/api/tickets/1/status \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d "{\"status\":\"IN_PROGRESS\"}"
```

Add a comment:

```bash
curl -X POST http://localhost:8090/api/tickets/1/comments \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d "{\"visibility\":\"PUBLIC\",\"body\":\"Working on this now.\"}"
```

## Reports API Examples

Reports default to the last 30 days unless date parameters are provided.

```bash
curl -H "Authorization: Bearer <token>" \
  "http://localhost:8090/api/tickets/reports/engineer-summary"

curl -H "Authorization: Bearer <token>" \
  "http://localhost:8090/api/tickets/reports/requester-summary"

curl -H "Authorization: Bearer <token>" \
  "http://localhost:8090/api/tickets/reports/backlog-aging"

curl -H "Authorization: Bearer <token>" \
  "http://localhost:8090/api/tickets/reports/sla-buckets"

curl -H "Authorization: Bearer <token>" \
  "http://localhost:8090/api/tickets/reports/dashboard"
```

## User Management API Example

Create a user as admin:

```bash
curl -X POST http://localhost:8090/api/users \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d "{\"username\":\"newuser\",\"password\":\"changeMe123\",\"role\":\"ENGINEER\",\"enabled\":true,\"displayName\":\"New User\",\"title\":\"Support\",\"email\":\"new@company.local\"}"
```

List users:

```bash
curl -H "Authorization: Bearer <token>" http://localhost:8090/api/users
```

## Deploying on Koyeb

PulseDesk can be deployed as a single Spring Boot web service backed by PostgreSQL.

Required services:

- One Koyeb Web Service for the Spring Boot app
- One reachable PostgreSQL database

### Environment Variables

Set these in the Koyeb service:

```text
SPRING_DATASOURCE_URL=jdbc:postgresql://<host>:<port>/<database>?sslmode=require
SPRING_DATASOURCE_USERNAME=<username>
SPRING_DATASOURCE_PASSWORD=<password>
SECURITY_JWT_SECRET=<long-random-secret>
SECURITY_JWT_ISSUER=pulsedesk
SECURITY_JWT_EXPIRATION_SECONDS=3600
```

The app also supports Koyeb-style `DATABASE_URL` values such as:

```text
postgres://user:pass@host:5432/dbname
```

If `SPRING_DATASOURCE_URL` is not set, the app can convert `DATABASE_URL` to a JDBC URL at startup.

### Deployment Notes

- Runtime: Java 21
- Build: Maven
- Web entrypoint: Spring Boot
- Database: PostgreSQL
- Schema migrations: Flyway
- Required secrets: datasource credentials and JWT secret

## Production Hardening Ideas

Before publicly sharing a deployed version:

- Restrict Swagger in production.
- Replace seeded admin users with a proper admin bootstrap flow.
- Use a strong JWT secret.
- Configure production CORS rules.
- Add health/readiness endpoints for stricter deployment checks.
- Add monitoring and structured logs.

## Notes

- The UI is served from `src/main/resources/static/`.
- Flyway runs automatically on application startup.
- The database schema is versioned through migrations in `src/main/resources/db/migration`.
- Sample data is available in `scripts/seed_test_data.sql`.

## Author

**Abhishek Singh**

B.Tech Information Technology  
VIT Vellore

GitHub: `https://github.com/Abhisheksingh1811`
