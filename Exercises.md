# Exercises

Fifteen build-along tasks. Each has a task, an acceptance check you can run, and the file in
this repository that shows one correct answer. Build your own version first, then compare —
reading the solution before attempting it teaches nothing.

## Part 1 — Absolute Beginners

**1.1 Two routes.** `GET /` returns text; `GET /api/health` returns `{ status, uptime }`.
*Done when:* `curl localhost:3000/api/health` returns both keys.
*Compare:* `src/routes/health.route.js`

**1.2 Finish the To-do API.** Add `PATCH /todos/:id` and `DELETE /todos/:id` (204, no body).
Both 404 on an unknown id.
*Done when:* `curl -i -X DELETE localhost:3000/todos/1` returns 204.
*Compare:* `src/controllers/todos.controller.js`
*Trap:* `{"done": false}` is a real update — test for `undefined`, not truthiness.

**1.3 Reject bad input.** 400 with `{ error }` when `title` is missing, empty, or whitespace.
*Done when:* posting `{"title":"  "}` returns 400.
*Compare:* `src/schemas/todo.schema.js` (`.trim().min(1)`)

**1.4 Filter and page with query strings.** `?done=true&limit=2`, both optional.
*Done when:* `?done=false&limit=1` returns at most one unfinished todo.
*Compare:* `src/schemas/todo.schema.js`, `src/utils/pagination.js`
*Trap:* query values are strings — `"false"` is truthy.

## Part 2 — Intermediate

**2.1 An API-key middleware.** Reject requests without a matching `x-api-key` (401); mount it on
one resource only.
*Done when:* `/healthz` works without the key and the protected resource does not.
*Compare:* `src/middleware/requireAuth.js` (same shape, different credential)

**2.2 Split the monolith.** Four files: `app.js`, `server.js`, one route file, one controller.
Move state into a service.
*Done when:* every earlier curl still passes and `app.js` contains no handlers.
*Compare:* the whole `src/` tree

**2.3 One error handler.** Add `AppError`, replace every inline error status with a `throw`, add
a JSON 404 fallback.
*Done when:* `/nope` returns JSON, not Express's HTML page.
*Compare:* `src/errors/AppError.js`, `src/middleware/errorHandler.js`

**2.4 Schema validation.** `validate(schema)` middleware on POST and PATCH; delete the
hand-rolled checks.
*Done when:* `{"title":"ok","done":"yes"}` fails on type.
*Compare:* `src/middleware/validate.js`

**2.5 JWT + ownership.** Register, login, `requireAuth`, and scope every todo to its owner.
*Done when:* two users each see only their own todos.
*Compare:* `src/services/auth.service.js`, `src/services/todo.service.js`
*Trap:* return 404, not 403, for another user's record.

**2.6 Tests without a server.** Cover 201 create, 400 empty title, 404 unknown id, 401 no token.
*Done when:* `npx jest` passes and no port is bound.
*Compare:* `tests/todos.test.js`

## Part 3 — Advanced

**3.1 Harden it.** helmet, CORS allowlist, 100kb body cap, rate limit on auth, disable
`x-powered-by`.
*Done when:* rapid login attempts return 429 and `curl -I` reveals no framework.
*Compare:* `src/app.js`

**3.2 Pagination and caching.** Return `{ data, page, limit, total }`, cap `limit` at 100, send
`Cache-Control`.
*Done when:* `?limit=5000` returns 100 items.
*Compare:* `src/utils/pagination.js`

**3.3 Traceable logs.** Request id per request, echoed as a header, one structured line per
completed request. No secrets.
*Done when:* two concurrent requests are distinguishable in the logs.
*Compare:* `src/middleware/requestContext.js`

**3.4 Survive a deploy.** `/healthz`, `/readyz`, SIGTERM drain, forced exit after 10s.
*Done when:* `kill -TERM <pid>` during a slow request lets it finish.
*Compare:* `src/server.js`

**3.5 Ship it.** Dockerfile plus `.dockerignore`; config only from the environment.
*Done when:* the container serves the API and no secret appears in the image.
*Compare:* `Dockerfile`

## Going further

- Add a MongoDB repository driver (see [FAQ](FAQ))
- Add refresh-token rotation and revocation
- Add role-based authorisation (`admin` may read any user's todos)
- Replace disk uploads with object storage
- Add OpenAPI generation from the zod schemas
