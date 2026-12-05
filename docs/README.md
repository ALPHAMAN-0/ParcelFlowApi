# ParcelFlow API documentation

Index of the documents in this folder. Files that were already here are listed first, then the
docs-as-code set added on 2026-12-05.

## Existing documents

| Path | What it holds |
|------|---------------|
| [architecture.md](architecture.md) | Long-form architecture: rationale, data model, security model, operations, 20 inline decisions and the roadmap. |
| [diagrams](diagrams/) | Six Mermaid diagrams: system architecture, request lifecycle, role-based scoping, deployment, entity relationships and status machine. |
| [overview.bn.html](overview.bn.html) | Project overview in Bengali. |
| Project document in Bengali (PDF and DOCX, same base name) | Kept as it is. Open it from this folder. |

The API usage guide, the setup steps and the endpoint reference are in the root
[README.md](../README.md). The Postman collection is at the root as well.

## Docs-as-code set

| Path | What it holds |
|------|---------------|
| [architecture](architecture/README.md) | arc42 architecture, twelve sections. Start at its README. |
| [adr](adr/README.md) | Architecture decision records, with an index and a template. |
| [requirements](requirements/traceability-matrix.md) | Requirements traceability matrix: source, design, implementation, tests and status. |

Where a topic already has a document, the arc42 sections link to it rather than repeat it. For
example, the field-by-field data model is in [architecture.md](architecture.md) section 5.

## Docs as code

These rules apply to every change to this folder and to the code it describes.

1. Docs live in the repository next to the code. They are Markdown, and diagrams are Mermaid, so
   they render on GitHub without tools.
2. A change to behaviour, structure, configuration or an endpoint updates the docs in the same pull
   request as the code.
3. A new architectural decision gets a new ADR in the adr folder, numbered after the last one. An
   accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes it, and
   update the old one's status line only.
4. Every new requirement gets a row in the traceability matrix, with its ID, source, design link,
   implementation path, test path and status.
5. Every file path written in these docs must exist in the repository. Environment variable names
   are written, never their values.
6. Nothing in these docs holds a secret, a token, a password or a personal contact detail.
