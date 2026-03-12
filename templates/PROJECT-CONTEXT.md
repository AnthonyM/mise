# [Project Name] — Project Context

## Project Summary

<!-- What is this project? Why does it exist? What is its current status? -->

## Repository Layout

<!-- Top-level directory map with one-line descriptions. Example:
```
src/        core library code
tests/      integration and unit tests
docs/       user-facing documentation
scripts/    build and deployment helpers
```
-->

## Components

<!-- Key components, what each owns, its boundaries, and a pointer to its CONTEXT.md. Example:

### auth (`src/auth/`)
Handles user authentication and session management. See `src/auth/CONTEXT.md`.

### api (`src/api/`)
HTTP API layer. Translates requests to domain operations. See `src/api/CONTEXT.md`.
-->

## Build & Test

<!-- How to build, run, and test the project. Include commands, toolchain, and any environment setup. Example:
```
cargo build          # build
cargo test           # run tests
cargo run            # run locally
```
-->

## Key Decisions

<!-- Architectural decisions with rationale. Example:

**Chose PostgreSQL over SQLite** — need concurrent writes from multiple workers; SQLite's write lock would be a bottleneck.

**No ORM** — query complexity is high enough that the abstraction leaks; raw SQL is clearer.
-->

## Conventions

<!-- Naming, code style, patterns to follow or avoid. Example:

- Snake_case for all identifiers
- Errors are returned, never thrown
- All public functions have doc comments
-->

## In-Progress Work

<!-- Current focus, known issues, what's being actively worked on. -->

## Open Questions

<!-- Unresolved design questions. Remove entries when resolved. -->
