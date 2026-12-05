# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was written, not the date of the decision.

**Legacy reference**: none. This is the first record in `docs/adr/`.

## Context

The repository already explains many decisions in `docs/architecture.md` section 10. That section numbers them ADR-001 to ADR-020 inside one long file. Some source comments cite those numbers, for example `src/middleware/authorize.js` and `src/utils/password.js`. A single file makes it hard to link one decision, see its status, or add a new one without editing old text.

## Decision

We record architecture decisions as one Markdown file each in `docs/adr/`, using the Nygard format from adr.github.io. Files are numbered `NNNN-kebab-case-title.md`. An accepted ADR is never rewritten. A later decision supersedes it with a new ADR that names the old one. The index is `docs/adr/README.md`.

## Alternatives Considered

### Alternative 1: Keep all decisions in docs/architecture.md section 10
- **Pros**: Already exists. One place to read the whole rationale.
- **Cons**: One file grows with every decision. No per-decision status or date. Harder to link from pull requests.
- **Why not**: The new ADRs link to the old section, so both can coexist. The older inline list stays as it is.

### Alternative 2: Use a wiki or an external tool
- **Pros**: Rich editing and search.
- **Cons**: Lives outside the repository, so it is not reviewed with the code.
- **Why not**: (inferred) The brief for this docs set asks for docs in the repository, next to the code.

## Consequences

### Positive
- Each decision has its own file, status and link.
- Changes to decisions go through the same pull request review as code.

### Negative
- Two numbering schemes exist for a while: the inline `ADR-001` to `ADR-020` in `docs/architecture.md`, and the file numbers here. Each new ADR names its legacy ID where one exists.

### Risks
- Contributors may keep adding decisions only to `docs/architecture.md`. The rules in `docs/README.md` say new decisions get a new ADR.
