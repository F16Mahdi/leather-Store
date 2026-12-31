# Leather Store

Leather Store is an e-commerce project for the Iranian leather goods market.
Retail customers will be able to buy products, and wholesale customers will be able to request quotes.

## Current status

The backend starts an HTTP server and reports its health. The frontend is planned.

## Backend build

The single Maven project `com.leatherstore:backend` uses YAML configuration and
packages an executable JAR. Business features share one deployment. Lombok is
available for boilerplate, with business rules kept explicit.

The current build uses Java 25 LTS and Spring Boot 4.2.1. Maven Wrapper 3.4.0
pins Maven 3.10.3 and verifies the distribution checksum for consistent builds.

## Build and run the backend

With JDK 25 installed, run these commands from the repository root:

```sh
cd backend
./mvnw clean verify
./mvnw spring-boot:run
```

Open `http://localhost:8080/actuator/health` to check the application. Press Ctrl+C to stop it.
On Windows, use `mvnw.cmd`.

In IntelliJ IDEA, open `backend/pom.xml` as a Maven project. Set the Project SDK,
Maven importer JDK, and Maven runner JRE to JDK 25. Choose **Maven Wrapper** under
**Maven home path** for builds. If the wrapper import fails, you can use IntelliJ
bundled Maven for local import, then switch back to the wrapper. Run
`LeatherStoreApplication.main` with the project SDK.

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

- `backend/` — Spring Boot application
- `frontend/` — planned Next.js application
- `infrastructure/` — planned infrastructure and deployment files
- `.github/workflows/` — planned CI/CD workflows
- [docs/adr/](docs/adr/README.md) — guide to recording architecture decisions

See [AGENTS.md](AGENTS.md) for engineering guidelines and open decisions.
