# arc42: architecture of ParcelFlow API

ParcelFlow API is a Node.js 22 and Express 5 REST service over PostgreSQL 16, accessed through
Prisma 6. It is one deployable modular monolith with layers: entry point, app factory, middleware,
feature modules, a dependency-free domain module for the parcel status flow, and shared utilities.
Clients authenticate with a JWT. The role is checked on every endpoint, and the record scope is
checked in every parcel query. Every status change is written to an append-only history table in
the same transaction as the parcel update.

This folder follows the [arc42](https://arc42.org) template, one file per section. The diagrams live
in the [C4 model](../03-c4-model/README.md), and the decisions in the [ADR index](../04-adr/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The JSON backend for a parcel delivery operation: features, quality goals and stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node 22, ES modules, PostgreSQL 16 with Prisma 6, two database URLs, optional Redis |
| 3 | [Context and scope](03-context-and-scope.md) | The actors, the frontend and API clients, PostgreSQL and optional Redis, and what is out of scope |
| 4 | [Solution strategy](04-solution-strategy.md) | The main technology choices, each linked to its ADR |
| 5 | [Building block view](05-building-block-view.md) | The layers and feature modules, with their source paths and service functions |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: login, status change, parcel creation and role change |
| 7 | [Deployment view](07-deployment-view.md) | Local Docker setup, the documented hosted setup, and the environment variables |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, authorization, validation, errors, logging, rate limits, persistence |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The index of the seven ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | The quality tree and twelve quality scenarios with their measures |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Known gaps: no automated tests, an unignored `.env`, open CORS, rate-limit weak points |
| 12 | [Glossary](12-glossary.md) | Domain terms and acronyms |

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md),
[§4](04-solution-strategy.md) and [§5](05-building-block-view.md).

## Related documents

- [Requirements traceability matrix](../05-rtm/README.md): every requirement with its design, code,
  tests and status. arc42 §1 and §10 cite its IDs.
- [Other documentation](../README.md#other-documentation): the project's own long-form architecture
  document, diagrams and the Bengali overview.
