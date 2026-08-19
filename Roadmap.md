# Roadmap

The repository is complete for the course as taught. Everything below is optional depth, not a
missing feature.

## Shipped — v1.0.0 (2026)

- Three-part reference API: routing, layering, auth, hardening
- Memory and PostgreSQL repository drivers behind one interface
- 30 tests covering the happy path and 400/401/404 per resource
- Docker, docker compose, GitHub Actions CI
- Seven documentation pages and six wiki pages

## Candidates for v1.1

| Item | Why | Difficulty |
|---|---|---|
| MongoDB repository driver | Completes the "swap the store" lesson | Low |
| Refresh-token rotation | 15-minute access tokens alone are impractical | Medium |
| Role-based authorisation | Shows authorisation beyond ownership | Low |
| OpenAPI generated from zod | One source of truth for schema and docs | Medium |
| Object storage for uploads | Container filesystems are ephemeral | Medium |

## Candidates for v2

- An ESM branch, for courses teaching modules first
- A TypeScript branch, sharing the same architecture
- Idempotency keys on `POST`
- Cursor pagination alongside page/limit
- Optional OpenTelemetry tracing beside the existing request ids

## Deliberately out of scope

| Not included | Reason |
|---|---|
| A frontend | Different course; the static page proves `express.static()` and stops there |
| An ORM | Hides the SQL the course wants students to see |
| In-process clustering | A deployment concern; it would obscure the shutdown logic |
| GraphQL | Worth teaching, but not in an Express fundamentals course |
| A plugin architecture | Complexity with no teaching payoff at this level |

## How to propose something

Open an issue describing the teaching value, not just the feature. Anything that makes the
course harder to follow will be declined here — and you remain free to fork and add it, with no
permission required.
