---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. How should decisions be recorded so they stay next to the
code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed in the same commit (or pull request) as the code change, and has a
well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes that alter the architecture include a new ADR, and the [ADR index](README.md) lists
every record.

## More Information

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`,
which had the same decision in another format. Its number and file name are kept: the file was
renamed to the name above.

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`docs/adr/` as added in commit `e6d2a9a` (2026-12-05). The older decisions in
`docs/architecture.md` section 10 are a separate list (ADR-001 to ADR-020); see the
[ADR index](README.md). MADR: https://adr.github.io/madr/
