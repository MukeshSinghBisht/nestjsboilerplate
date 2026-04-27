# GMS Backend

GMS Backend is the NestJS-based API service for the GMS logistics management platform.  
It provides the core backend foundation for authentication, masters, operations, billing, reporting, and background job processing.

## Tech Stack

| Component | Version |
|---|---|
| Node.js | 20+ |
| NestJS | 10+ |
| Prisma | 5+ |
| PostgreSQL | 15+ |
| Redis | 7+ |
| BullMQ | 5+ |

## Setup docs

- Local developer setup (manual prerequisites and optional Docker reference snippets): `developer_docs/LOCAL_SETUP.md`
- Deployment and infra setup checklist: `developer_docs/DEPLOYMENT_SETUP.md`
- Automated tests (unit vs e2e, prerequisites, CI): `developer_docs/TESTING.md`

## Documentation Index

- `developer_docs/LOCAL_SETUP.md` — Local environment setup for Windows/Linux, including database/Redis setup and troubleshooting.
- `developer_docs/DEPLOYMENT_SETUP.md` — Infra and deployment checklist for shared environments.
- `developer_docs/DEVELOPER_GUIDELINES.md` — Development standards, architecture rules, coding conventions, and implementation constraints.
- `developer_docs/DEVELOPER_GUIDELINES.md` — Includes repository foundation guidance (`BaseRepository`) and incremental adoption rules.
- `developer_docs/SERVICE_CREDENTIALS_REQUIREMENTS.md` — Service dependency and credential requirements for implementation phases.
- `developer_docs/ADDITIONAL_FEATURES_DB_DIAGRAM.md` — Canonical database design reference; update this document whenever Prisma schema/models are changed.
- `developer_docs/APIS.md` — Canonical API contract reference; must be updated whenever endpoints are added or changed.
- `developer_docs/TESTING.md` — Jest unit and e2e commands, local prerequisites, and CI behavior.
- `developer_docs/AUTH_RBAC_SMOKE_TEST.md` — Setup-time smoke checks for JWT access/refresh, Passport guards, and RBAC role/permission enforcement.
- `developer_docs/BRANCHING_STRATEGY.md` — Branch model, naming conventions, commit standards, and promotion flow (`dev -> qa -> uat -> prod`).
- `developer_docs/RELEASE_PROMOTION_CHECKLIST.md` — Step-by-step checklist for release promotion across environments and hotfix flow.
- `.github/pull_request_template.md` — Mandatory PR template for change summary, testing, migration impact, rollback, and reviewer context.
