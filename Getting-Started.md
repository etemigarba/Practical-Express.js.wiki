# Getting Started

## Prerequisites

- **Node.js 20 LTS or newer** — check with `node -v`
- npm 10+ (ships with Node 20)
- Optional: Docker, PostgreSQL 14+

Nothing else. The default storage driver is in-memory.

## Install and run

```bash
git clone https://github.com/etemi-joshua-garba/express-practical-course.git
cd express-practical-course
npm install
cp .env.example .env
npm run dev
```

`npm run dev` uses `node --watch` — no nodemon required.

Open `http://localhost:3000`. If you see the API index page, `express.static()` is working and
so is everything upstream of it.

## First request

```bash
curl localhost:3000/healthz
# {"status":"ok","uptime":3}
```

## Register, then use the token

```bash
TOKEN=$(curl -s -X POST localhost:3000/api/auth/register \
  -H 'Content-Type: application/json' \
  -d '{"email":"you@example.test","password":"correct horse battery"}' \
  | node -pe "JSON.parse(require('fs').readFileSync(0)).token")

curl -X POST localhost:3000/api/todos \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"title":"Read the source"}'

curl "localhost:3000/api/todos?limit=10" -H "Authorization: Bearer $TOKEN"
```

## Run the tests

```bash
npm test
```

No port is bound, because `src/app.js` and `src/server.js` are separate files.

## A reading order that works

1. `src/server.js` — how the process starts and stops
2. `src/app.js` — the middleware chain, in execution order
3. `src/routes/todos.route.js` — URL to handler
4. `src/controllers/todos.controller.js` — request in, response out
5. `src/services/todo.service.js` — the actual rules
6. `src/repositories/memory/todo.repository.js` — where the data lives

Then read `src/middleware/errorHandler.js` and it will be clear why no other file formats an
error.

## Common first stumbles

| Symptom | Fix |
|---|---|
| `EADDRINUSE` | `PORT=3001 npm run dev` |
| 401 everywhere | Send `Authorization: Bearer <token>` |
| `req.body` undefined in your own route | Register `express.json()` before it |
| Data gone after restart | Expected — the memory driver is per-process |

More in `docs/troubleshooting.md`.
