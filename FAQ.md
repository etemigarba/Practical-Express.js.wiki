# FAQ

### Do I need permission to use, fork, or teach from this?
No. MIT licence, 2026, Prof. Etemi Joshua Garba. Use it commercially, rename it, rewrite it.
Keep the copyright notice; that is the only condition. No request is necessary and none should
be sent.

### Why is there no database by default?
So `npm install && npm start` works everywhere with no setup. The memory driver implements the
same interface as the Postgres one, so swapping is a single environment variable plus
`npm install pg`.

### Why are `app.js` and `server.js` separate?
So the test suite can import the app without binding a port. It also means the signal handling
in `server.js` stays readable instead of being buried in route setup.

### Express 4 or 5?
5. The main difference for learners: Express 5 forwards rejected promises from async handlers to
`next()` automatically. `src/utils/asyncHandler.js` keeps the Express 4 wrapper available and
tested for anyone on the older version.

### Why does a stranger's todo return 404 instead of 403?
A 403 confirms the record exists. Returning 404 for anything the caller does not own leaks
nothing.

### Why is the same error returned for a wrong password and an unknown account?
A different message turns the login endpoint into an account-enumeration oracle.

### Why bcryptjs rather than bcrypt?
No native compilation, so `npm install` works on every machine in a classroom. In production
either is fine — argon2 is stronger still.

### Where do I put a new business rule?
`src/services/`. If you find yourself needing `req` or `res` to express it, the rule has been
mixed with transport concerns — split it.

### How do I add MongoDB?
Add `src/repositories/mongo/{user,todo}.repository.js` implementing the same methods, then
register it in the `drivers` map in `src/repositories/index.js`. No other file changes. That is
the point of the seam.

### Why does `?limit=5000` return only 100 items?
`utils/pagination.js` clamps it. An uncapped limit is a free denial of service.

### Can I use ESM instead of CommonJS?
Yes — convert consistently, then set `"type": "module"` in `package.json`. Mixed styles are the
only wrong answer.

### The rate limiter blocks my tests. Why not in this repo?
It is disabled when `NODE_ENV=test` (`src/config/index.js`). A limiter that throttles your own
fixtures produces flaky suites.

### Is this production-ready?
The shape is. Before real users, work through `SECURITY.md` — durable storage, secret rotation,
an explicit CORS allowlist, refresh tokens, and object storage for uploads.
