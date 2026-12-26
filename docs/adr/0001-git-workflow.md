# ADR 0001: Git branching and merge strategy

## Status

Accepted

## Context

The project has one main developer and needs a clear way to review changes, keep `main` usable, and avoid unnecessary workflow overhead.

## Decision

Use GitHub Flow. Keep `main` as the only permanent branch. Create short-lived branches from an up-to-date `main` with a clear goal and one of these prefixes: `feat/`, `fix/`, `refactor/`, `chore/`, `docs/`, or `ci/`.

Send code changes through Pull Requests. The owner may review and merge their own PRs after running relevant tests and reviewing the diff. Squash merge with a Conventional Commit message, then delete the task branch. Do not push directly to `main` after initial setup. Protect `main` after CI is ready. Commit and push only with clear owner approval.

## Reasons

GitHub Flow fits this project because it has one main developer and no need for release or integration branches. Each task can be reviewed and merged independently. Git Flow adds long-lived branches and release coordination that would create extra work for this project without a current need.

## Consequences

Short-lived branches and PRs keep changes focused and provide a review record. Squash merges keep the `main` history centered on completed tasks. Self-review lets the owner keep work moving while still checking tests and the diff.

PRs and branch cleanup add steps to small changes. Squashing removes the individual branch commits from `main` history. Until CI is ready, the owner must run relevant checks before merging. Branch protection is deferred until CI can provide reliable checks.
