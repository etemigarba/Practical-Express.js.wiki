# Glossary

**AppError** — an `Error` subclass carrying the HTTP status it should produce, so any layer can
throw and one handler formats the response.

**Authentication** — proving who the caller is. Here: verifying a JWT and setting `req.user`.

**Authorisation** — deciding what that caller may do. Here: ownership checks in the service.

**bcrypt** — a deliberately slow password hashing function. Slowness is the feature.

**Body parser** — middleware turning a raw request body into `req.body`. Built into Express
since 4.16 as `express.json()`; the separate `body-parser` package is no longer needed.

**Controller** — the layer that reads the request, calls one service, and sends the response.

**Correlation id (request id)** — a unique id per request, echoed as `X-Request-Id` and attached
to every log line, so one request can be traced under concurrency.

**CORS** — the browser rule deciding which origins may call your API. Configured as an
allowlist, never `*` in production.

**Graceful shutdown** — on SIGTERM: stop accepting connections, finish in-flight requests,
release resources, exit 0.

**Helmet** — middleware setting security-related HTTP response headers.

**JWT** — a signed token carrying claims. **Signed, not encrypted**: anyone can read the payload.

**Liveness vs readiness** — `/healthz` asks whether the process is alive; `/readyz` asks whether
it should receive traffic.

**Middleware** — a function `(req, res, next)` in the request pipeline. It acts, then calls
`next()` or responds and stops.

**Multer** — middleware that parses `multipart/form-data` uploads.

**N+1 query** — one query for a list plus one per item. The usual reason an API is slow.

**Pagination cap** — a server-side maximum on `limit`. A denial-of-service control, not a nicety.

**Parameterised query** — SQL where values are placeholders (`$1`) rather than concatenated
strings. The defence against SQL injection.

**pino** — a fast JSON logger. Logs go to stdout; the platform ships them.

**Rate limiting** — capping requests per client per window, applied here to `/api/auth`.

**Repository** — the layer that talks to storage, behind one interface so drivers can be swapped.

**Router** — `express.Router()`, a mountable group of routes. One per resource.

**Service** — the layer holding business rules. Never touches `req`, `res`, or SQL.

**SSE (server-sent events)** — one-way server-to-client streaming over plain HTTP.

**Supertest** — drives an Express app in tests without binding a port.

**trust proxy** — tells Express to read the real client IP from proxy headers. Without it, rate
limiting sees one IP for everyone.

**zod** — the schema library used to validate and coerce input at the edge.
