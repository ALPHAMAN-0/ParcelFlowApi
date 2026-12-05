# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section.

ParcelFlow API is a Node.js 22 and Express 5 REST service over PostgreSQL 16, accessed through
Prisma 6. It is one deployable modular monolith with a layered structure: routes, controllers,
services, and a dependency-free domain module for the parcel status flow. Clients authenticate with
a JWT, and the role and the record scope are checked on every request. Every status change is
written to an append-only history table in the same transaction.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

## Related existing documents

- [docs/architecture.md](../architecture.md): the original long-form architecture document. It holds
  the field-by-field data model, the 20 inline decisions and the full roadmap. These arc42 files link
  to it rather than repeat it.
- [diagrams](../diagrams/): six Mermaid diagrams (system architecture, request lifecycle,
  role-based scoping, deployment, entity relationships and status machine).
- [root README](../../README.md): setup, environment variables and the endpoint reference.
- [adr folder](../adr/README.md): architecture decision records.
- [traceability matrix](../requirements/traceability-matrix.md): requirements and their design, code and tests.
