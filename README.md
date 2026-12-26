<p align="center">
  <a href="https://www.ogero.gov.lb/">
    <img src="assets/ogero-logo.jpg" alt="Ogero" width="170">
  </a>
</p>

<h1 align="center">Ogero — Software Engineering Internship</h1>

<p align="center">
  <strong>Administration Console &amp; Access Management API</strong><br>
  May – November 2025 · Remote internship
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black">
  <img alt="Java" src="https://img.shields.io/badge/Java-17-E76F00">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-3.3-6DB33F?logo=springboot&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white">
  <img alt="JWT" src="https://img.shields.io/badge/Auth-JWT-24292F">
</p>

## Overview

This repository documents two software engineering tasks completed during my internship at **Ogero**, Lebanon's telecommunications operator. The work explores administration interfaces, relational data modeling, REST API development and role-based access control.

The two tasks are independent implementations of complementary administration concepts: a React interface driven by local demonstration data and a Java/Spring Boot API backed by PostgreSQL. The React prototype is not connected to the API in this repository.

## 1. React administration console

A browser-based administration dashboard built with React, Vite, Bootstrap and React Bootstrap.

- Separate views for users, permissions, roles and organizational hierarchy
- Interactive data tables with search, column sorting and pagination
- Row selection, bulk deletion and undo functionality
- Sidebar and sequential navigation between administration views
- Local JSON demonstration datasets

Changes are held in React state rather than a persistent database.

## 2. Java access management API

A RESTful backend built with Java 17, Spring Boot, Spring Security, Spring Data JPA and PostgreSQL.

- Authentication using JSON Web Tokens (JWT)
- BCrypt password hashing
- Administrator-restricted CRUD endpoints for users, roles and permissions
- Many-to-many user/role and role/permission relationships
- Parent-role relationships for modeling role hierarchy
- Repository and service layers for persistent data access
- Initial administrator and permission seeding

The API uses role-based authorization annotations; role hierarchy and permissions are represented in the data model. This is a training implementation, not an assertion of production security or comprehensive permission enforcement.

## Architecture

```mermaid
flowchart LR
    A[React admin console] --> B[Local JSON data]
    C[API client] --> D[Spring Boot REST controllers]
    D --> E[Spring Security and JWT]
    D --> F[Services and JPA repositories]
    F --> G[(PostgreSQL)]
```

## Technology stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, Vite, Bootstrap, React Bootstrap, JavaScript |
| Backend | Java 17, Spring Boot 3.3, Spring Security, Spring Data JPA |
| Database | PostgreSQL, Hibernate |
| Authentication | JWT (Auth0 Java JWT), BCrypt |
| Build tools | Gradle, npm |

## Repository structure

```text
.
├── react_admin.consol_project/
│   ├── public/src/                 # React components and JSON data
│   ├── package.json
│   └── vite.config.js
├── java_SpringBoot+postgresSQL_project/
│   └── ogero-api-ready/
│       ├── src/main/java/           # Controllers, models, services, security
│       ├── src/main/resources/      # Environment-based configuration
│       └── build.gradle
└── README.md
```

## Getting started

### Frontend

Use Node.js 20.19+ or 22.12+ and npm.

```powershell
cd react_admin.consol_project
npm ci
npm run dev
```

Open the development URL shown by Vite.

### Backend

Install Java 17, a compatible Gradle 8.x distribution and PostgreSQL. Create a local database and a database user with access to it (for example, a database named `ogero_db`). Set these variables in your local environment before starting the API.

| Environment variable | Purpose |
| --- | --- |
| `OGERO_DB_URL` | Optional JDBC URL; defaults to `jdbc:postgresql://localhost:5432/ogero_db` |
| `OGERO_DB_USER` | PostgreSQL username |
| `OGERO_DB_PASSWORD` | PostgreSQL password |
| `OGERO_JWT_SECRET` | Unique, random JWT signing secret; use at least 32 random bytes |
| `OGERO_ADMIN_PASSWORD` | Strong initial password for the local `admin` account on a fresh database |

```powershell
cd "java_SpringBoot+postgresSQL_project/ogero-api-ready"
gradle bootRun
```

The API listens on port **8080**. Configure actual credentials locally; never commit them to the repository. A previously seeded administrator must have its password changed in the existing database separately.

## REST API

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/login` | Authenticate and receive a JWT |
| GET, POST | `/api/users` | List or create users |
| GET, PUT, DELETE | `/api/users/{id}` | Retrieve, update or delete a user |
| GET, POST | `/api/roles` | List or create roles |
| GET, PUT, DELETE | `/api/roles/{id}` | Retrieve, update or delete a role |
| GET, POST | `/api/permissions` | List or create permissions |
| GET, PUT, DELETE | `/api/permissions/{id}` | Retrieve, update or delete a permission |

Send the JWT as an `Authorization: Bearer <token>` header for administrator endpoints. When creating a user, supply a unique password (at least 12 characters and no more than 72 UTF-8 bytes) along with the user details.

## Portfolio scope

This repository preserves the internship tasks as a learning and portfolio reference. Credentials and local build artifacts are excluded from the intended published source. Use only demonstration data and local development environments; a production deployment would require additional security review and testing.

## Author

**Amar Masalkhi Farshoukh**  
Software Engineering Trainee — Ogero, May–November 2025

[GitHub](https://github.com/amarfarshoukh)

Ogero's branding identifies the internship host and does not imply endorsement. Logo source: [Ogero Telecom](https://x.com/OgeroTelecom).
