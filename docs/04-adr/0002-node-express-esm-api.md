---
status: accepted
date: 2026-08-27
decision-makers: project maintainers
---

# Use Node.js 22 with Express 5 and plain ES modules

## Context and Problem Statement

The service is a JSON REST API for one parcel delivery flow with three roles. It has no front end
and no background workers. Which runtime, web framework and module system should it use, and how
should it read its configuration?

## Decision Drivers

* No build step between the source and the running process (inferred from the scripts)
* Configuration from a `.env` file without an extra dependency
* Errors from async route handlers reach one error handler without wrappers

## Considered Options

* Node.js 22 with Express 5 and plain ES modules
* TypeScript on Node.js
* Node.js with the `dotenv` package for configuration
* A different web framework (for example Fastify or NestJS)

## Decision Outcome

Chosen option: "Node.js 22 with Express 5 and plain ES modules", because the code runs directly
with `node src/server.js`, reads a `.env` file with the built-in `process.loadEnvFile()`, and
Express 5 forwards rejected promises to `src/middleware/errorHandler.js`.

### Consequences

* Good, because `npm start` runs `node src/server.js` with no compile step.
* Good, because route handlers need no try/catch wrappers. Express 5 forwards rejected promises.
* Good, because Express 5 makes `req.query` read-only, so `src/middleware/validate.js` stores parsed
  values on `req.validated` instead.
* Bad, because there are no static types. Correctness depends on tests, and few exist (see
  [RTM](../05-rtm/README.md), NFR-13).
* Bad, because the Node 22 floor is a hard requirement, not a preference.
* Bad, because Express and Node major versions move on their own schedule. An upgrade needs a
  check of the middleware order in `src/app.js`.

### Confirmation

`package.json` sets `"type": "module"` and `"engines": { "node": ">=22" }`, and `.node-version`
pins `22.18.0`. `src/config/env.js` calls `process.loadEnvFile()`. A change that adds a build step
or a configuration package should be reviewed against this record.

## Pros and Cons of the Options

### TypeScript on Node.js

* Good, because static types cover requests, services and Prisma results.
* Bad, because it needs a compile step or a loader. The repository has no TypeScript files or
  configuration (inferred: the project chose not to add one).
* Bad, because the Zod schemas already give run-time checks of input (inferred).

### Node.js with `dotenv`

* Good, because it is widely used.
* Bad, because it adds a dependency that Node 22 makes unnecessary.

### Another web framework (Fastify or NestJS)

* Good, because they offer built-in schema validation or a module system.
* Bad, because they use a different middleware model. The repository does not compare frameworks
  (inferred: the code uses Express middleware and Zod validation directly).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`package.json` (first added 2026-08-27, commit `1b35123`; Express in the same period),
`.node-version`, `src/config/env.js`, `src/app.js`, `src/middleware/errorHandler.js`.
The original reasoning was not recorded; points marked (inferred) are reconstructed.
Related legacy notes: `docs/architecture.md` ADR-001 (modular monolith) and ADR-003 (native `.env`
loading).
