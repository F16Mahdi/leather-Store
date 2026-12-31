# Project engineering guidelines

These instructions apply across the repository. The platform serves the Iranian leather goods market with retail purchases (B2C) and wholesale quotation requests (B2B).

## Confirmed decisions

### Architecture and tooling

- Use a monorepo. Keep the backend and frontend independently buildable and deployable.
- Build the backend as a modular monolith. Organize code by business feature. Apply pragmatic DDD-lite by keeping business rules and invariants in the module that owns them.
- Respect module boundaries. Use a module's public interface to access its behavior and keep implementation details private.
- Keep the core e-commerce system independent of product type so it can support other product categories without unnecessary complexity.
- The planned logical modules are Identity, Customer, Catalog and Pricing, Inventory, Cart, Order, Payment, Shipping, Wholesale, and Common.
- Keep operations simple. Do not introduce microservices, Kafka, or Kubernetes at this stage.
- Use Java 25 LTS, Spring Boot, Apache Maven, and PostgreSQL for the backend.
- Use Next.js, React, and TypeScript for the frontend.
- Use Docker, Docker Compose, and Nginx for deployment tooling. Use Git and GitHub for version control and collaboration.

### Backend build and packaging

- Use one Maven project with group ID `com.leatherstore` and artifact ID `backend`.
  Organize business modules by feature within the application.
- Use the Maven Wrapper for reproducible builds, YAML for application configuration,
  and an executable JAR for deployment.
- Use Lombok selectively for boilerplate. Keep business rules and invariants explicit.

### Current backend versions

The approved bootstrap uses Java 25 LTS, Spring Boot 4.2.1, Maven 3.10.3,
and Maven Wrapper 3.4.0. Verify compatibility against official sources before
changing versions or initializing another application.

### Authentication and authorization

- Authenticate customers with a phone number and SMS one-time password (OTP). Use server-side sessions instead of JWTs.
- Keep internal user identifiers independent of phone numbers. Support multiple roles per user.
- Enforce permissions and resource ownership on the backend for every protected operation. Frontend checks alone are insufficient.

### Implementation and verification

The simplicity guidelines below draw on [Ponytail by Dietrich Gebert](https://github.com/DietrichGebert/ponytail). Project-specific requirements take precedence.

- Before editing, trace the affected behavior through callers, configuration, tests, and fixtures. Check the owning module's business invariants and update all affected code and supporting files as needed.
- Choose the smallest complete, correct, readable, and maintainable solution. Avoid unrequested features and premature optimization.
- Before writing new code, look first for suitable project code, then standard libraries and native platform or framework capabilities, then installed dependencies.
- Prefer simple, explicit code. Apply SOLID pragmatically. Add abstractions and dependencies only when they address a concrete need.
- Never trade security, validation, error handling, accessibility, data integrity, module boundaries, or meaningful automated tests for fewer lines of code.
- Document intentional technical shortcuts near the affected code using `shortcut: <known limitation>, <specific condition for upgrading>`.
- Validate external input. Never hardcode credentials or secrets.
- Manage database schema changes through migrations.
- Write meaningful automated tests for changed behavior, including relevant failure cases, business invariants, and access restrictions.
- Run relevant checks and report what ran, what passed or failed, and what was skipped and why. Never claim success without a successful run.

## Git workflow

- Use GitHub Flow with `main` as the only permanent branch. Start short-lived task branches from an up-to-date `main`, using `feat/`, `fix/`, `refactor/`, `chore/`, `docs/`, or `ci/` prefixes and a clear goal.
- Send code changes through Pull Requests. The owner may review and merge their own PRs after running relevant tests and reviewing the diff. Use Squash Merge and Conventional Commit messages, then delete the task branch.
- Do not push directly to `main` after initial setup. Protect `main` after CI is ready. Commit and push only with clear owner approval.

## Decisions still open

- Administrative authentication requirements need owner input. Do not assume the customer flow applies to administrators.
- Frontend dependency versions remain open.

## Working with the owner

- The human developer owns business and architectural decisions. Separate confirmed requirements from proposals. Ask for clarification when missing requirements affect the work. Never invent business rules.
- Keep explanations concise. Explain important trade-offs in practical terms to support learning across backend engineering, architecture, security, networking, and DevOps.
- Obtain agreement before changing the architecture. Document significant decisions and their rationale.
- Inspect the working tree first. Preserve existing work and keep changes small, focused, and reviewable.
- Never run destructive commands or modify files outside the project workspace. Commit or push only with explicit approval for that action.
