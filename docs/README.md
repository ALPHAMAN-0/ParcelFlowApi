# ParcelFlow API: documentation

ParcelFlow API is a JSON REST backend for a parcel delivery operation. Customers create parcels and
follow them, delivery staff move them through a fixed status flow, and admins assign staff and read
statistics. It is written in Node.js 22 with Express 5, PostgreSQL 16 and Prisma 6.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) and [arc42 §11 risks](02-arc42/11-risks-and-technical-debt.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) and the root [README](../README.md) for setup steps |

## Other documentation

These files were in `docs/` before the five-pillar set was added. They are kept as they are, and the
pillars link to them where useful.

- [architecture.md](architecture.md): the long-form architecture document. It holds the field-by-field
  data model (section 5), the 20 inline decisions (section 10) and the roadmap (section 11).
- [diagrams](diagrams/): six Mermaid diagrams: `system-architecture.mmd`, `request-lifecycle.mmd`,
  `rbac-scoping.mmd`, `deployment.mmd`, `erd.mmd` and `status-machine.mmd`.
- [overview.bn.html](overview.bn.html): project overview in Bengali.
- Project document in Bengali, as a PDF and a Word file in this folder (same base name). Open them
  from this folder.
- [Root README](../README.md): setup, environment variable names, the endpoint reference and the
  Postman collection (`ParcelFlow.postman_collection.json` at the repository root).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `e6d2a9a` | Whole repository. Migrated from the 2026-12-05 layout (`docs/architecture/`, `docs/adr/`, `docs/requirements/`) to the five pillars. Seven ADRs, one new (ADR-0007). |
