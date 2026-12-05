# ADR-0002: Node.js 22 with Express 5 and plain ES modules

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

**Legacy reference**: `docs/architecture.md` ADR-003 (native `.env` loading) and ADR-001 (modular monolith) cover related points.

## Context

The service is a JSON REST API for one parcel delivery flow with three roles. It has no front end and no background workers. `package.json` sets `"type": "module"` and `"engines": { "node": ">=22" }`. `.node-version` pins `22.18.0`. The code calls `process.loadEnvFile()` in `src/config/env.js`. `README.md` says Node 22 is required for this reason. Express 5 is in `package.json` dependencies.

## Decision

We build the HTTP API on Express 5 running on Node.js 22. The code is plain JavaScript using ES modules, with no build step.

## Alternatives Considered

### Alternative 1: TypeScript on Node.js
- **Pros**: Static types for requests, services and Prisma results.
- **Cons**: Needs a compile step or a loader. No TypeScript config is in the repository.
- **Why not**: (inferred) The repository has no TypeScript files or config. Run-time checks come from Zod schemas in each module instead.

### Alternative 2: The dotenv package for configuration
- **Pros**: Widely used.
- **Cons**: One more dependency.
- **Why not**: `src/config/env.js` reads the env file with the built-in `process.loadEnvFile()`. Node 22 makes the package unnecessary.

### Alternative 3: A different web framework (for example Fastify or NestJS)
- **Pros**: Built-in schema validation or a module system.
- **Cons**: Different middleware model.
- **Why not**: (inferred) The repository does not say. The code uses Express middleware and Zod validation directly.

## Consequences

### Positive
- One runtime and no build step. `npm start` runs `node src/server.js`.
- Express 5 forwards rejected promises to `src/middleware/errorHandler.js`, so route handlers need no try/catch wrappers.
- Express 5 makes `req.query` read-only. `src/middleware/validate.js` therefore writes parsed values to `req.validated`.

### Negative
- No static types. Correctness depends on tests, and few exist (see [the risks chapter](../architecture/11-risks-and-technical-debt.md)).
- The Node 22 floor is a hard requirement, not a preference.

### Risks
- Express and Node major versions move on their own schedule. Upgrades need a check of the middleware order in `src/app.js`.
