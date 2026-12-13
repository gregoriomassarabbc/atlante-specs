# Backend scaffolding & architecture

| | |
|---|---|
| ID | `be-scaffolding` |
| Area | Backend |
| Size | M |
| Wave | 1 |
| Depends on | none |
| Unlocks | `be-common` |

## Goal
Spring Boot (Kotlin) modular monolith with the agreed modules, profile-specific Postgres schema handling, logging, health endpoint, Dockerfile, and CI build/test.

## In scope
- Kotlin Spring Boot project and build setup
- Gradle modules `:app`, `:common`, `:user` and `:board`; boards, columns, cards, labels, and import/export live in `:board`
- Postgres connection through `DB_URL`, `DB_USERNAME` and `DB_PASSWORD`; dev uses the Supabase dev branch through its session pooler on port 5432
- Local Postgres is also supported by setting `DB_*`; no compose file or extra local profile is required
- Dev schema uses Hibernate `ddl-auto: update` with Flyway disabled; existing data is retained
- Prod schema uses Flyway with Hibernate `ddl-auto: validate`; a baseline migration from the initial entities is required before the first production deploy
- Schema ownership is split between `:user` (`user_service`) and `:board` (`board_service`)
- Postgres 17 Testcontainers tests use Hibernate `create-drop` and Flyway disabled until the baseline migration exists
- Logging, health endpoint
- Dockerfile
- CI: build + tests incl. DB-backed integration tests

## Out of scope
- Error handling, security, SpringDoc, validation (`be-common`)
- Server provisioning and CD (`infra-vps`)

## Builds on
- Nothing (root chunk)

## Provides
- Bootable service skeleton, migration pipeline, Postgres-backed test setup, container image

## Done when
- Service boots locally against Postgres
- Health endpoint responds
- CI builds and runs tests
- Docker image builds

## Decisions from the breakdown
- Kotlin + Spring Boot (user decision).
- PostgreSQL on Supabase, used purely as a database; the backend uses the dev branch through its session pooler on port 5432.
- The backend modules are `:app`, `:common`, `:user` and `:board`; labels and transfer/import-export behavior do not get separate Gradle modules.
- Dev uses Hibernate schema update with Flyway off. Production uses Flyway and `validate`, with a baseline migration required before the first deploy.
- A local Postgres can be selected through `DB_*` configuration without an additional profile or compose setup.

The open questions about module count, persistence, migration handling, test database, and CI provider are settled by these decisions.
