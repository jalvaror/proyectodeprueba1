# Software Engineering Portfolio Project

[Versión en español](README.md)

A personal software engineering project by **Álvaro Fábrega, Software Engineer**. Its goal is to build a working solution while applying sound practices in software design, backend development, database management, testing, security, and documentation.

> **Status:** early development stage. This repository currently contains the monorepo structure, a starter API, and an initial data schema. Planned features should not be considered implemented until supported by working code and tests.

## Goals

- Design and build a maintainable application with modular architecture.
- Develop a REST API using TypeScript and Node.js.
- Model and persist data in PostgreSQL with Prisma.
- Add automated tests, input validation, and consistent error handling.
- Document technical decisions and product evolution.
- Explore a React Native and Expo mobile application in a later stage.

## Current and planned stack

| Area | Technology | Status |
|---|---|---|
| Backend | Node.js, Express, TypeScript | Initial foundation |
| Persistence | PostgreSQL, Prisma | Initial schema and migration |
| HTTP security | Helmet, CORS | Basic configuration |
| Mobile app | React Native, Expo, TypeScript | Planned; no working implementation currently visible |
| Quality | Tests, linting, CI | To be completed |

## Architecture

This repository uses a **monorepo** with a **modular monolith** API. This keeps operational complexity low while separating responsibilities without introducing microservices prematurely.

```text
.
├── apps/
│   ├── api/             # Node.js + Express API
│   └── mobile/          # Mobile application (planned)
├── packages/
│   └── shared-types/    # Shared types (to be developed)
├── docs/                # Technical documentation
├── PLAN_PROYECTO.md
└── README.md
```

## Requirements

- Node.js and npm compatible with the project dependencies.
- PostgreSQL for persistence operations.
- A valid `DATABASE_URL` environment variable for Prisma commands.

## Getting started

1. Clone the repository.
2. Install dependencies from the repository root:

   ```bash
   npm install
   ```

3. Configure environment variables using `.env.example` as a reference. Never commit real credentials.
4. Generate the Prisma client from the repository root:

   ```bash
   npm run db:generate
   ```

5. Start the API in development mode:

   ```bash
   npm run dev:api
   ```

Complete the database configuration and migrations for your local environment before using features that depend on PostgreSQL.

## Initial endpoints

| Method | Route | Purpose |
|---|---|---|
| GET | `/` | Basic service information |
| GET | `/api/health` | Health check |

## Quality and security

Security and quality are project goals. The current setup includes Helmet and basic CORS configuration. Additional controls still need to be implemented and verified, including input validation, rate limiting, authentication, authorization, automated tests, and environment-specific security settings.

## Roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md) for upcoming milestones and implementation status.

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [PostgreSQL setup](docs/POSTGRES_SETUP.md)
- [Project plan](PLAN_PROYECTO.md)
- [README in Spanish](README.md)

## Author

**Álvaro Fábrega** — Software Engineer.

This project is part of my professional portfolio and evolves incrementally. Decisions and features will be documented as they are implemented and validated.
