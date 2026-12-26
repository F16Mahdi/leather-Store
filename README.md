# Leather Store

Leather Store is an e-commerce project for the Iranian leather goods market.
Retail customers will be able to buy products, and wholesale customers will be able to request quotes.

## Current status

The repository is in early setup. Neither application has been created yet.

## Confirmed architecture

- The backend and frontend share one repository. Each can be built and deployed independently.
- The backend will run as one application with modules organized by business feature.
  In this modular monolith, each module owns its business rules and exposes a public interface.
- Customers will sign in with a phone number and a one-time SMS code.
  The backend will manage sessions and check permissions and resource ownership.

## Confirmed technologies

- Backend — Java 25 LTS, Spring Boot, Apache Maven, PostgreSQL
- Frontend — Next.js, React, TypeScript
- Deployment — Docker, Docker Compose, Nginx
- Collaboration — Git and GitHub

## Planned repository structure

- `backend/` — planned Spring Boot application
- `frontend/` — planned Next.js application
- `infrastructure/` — planned infrastructure and deployment files
- `.github/workflows/` — planned CI/CD workflows
- [docs/adr/](docs/adr/README.md) — guide to recording architecture decisions

See [AGENTS.md](AGENTS.md) for engineering guidelines and open decisions.
