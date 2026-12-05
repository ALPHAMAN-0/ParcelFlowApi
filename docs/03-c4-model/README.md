# C4 model

The [C4 model](https://c4model.com) shows the architecture as a set of maps at different zoom
levels, like maps at different scales. Each level answers a different question, and each page
below is one level.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | ParcelFlow API as one box, its users and the external systems it talks to | Everyone |
| 2 | [Containers](02-container.md) | The runnable parts (API Server, PostgreSQL database, Redis) and how they talk | Technical people |
| 3 | [Components](03-component.md) | The main parts inside the API Server (middleware, modules, domain rules) | Developers |
| 4 | [Code](04-code.md) | The core data model (entities and enums) | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run: a developer machine and the hosted setup | Developers, operators |

A "container" in C4 is anything that runs or stores data separately. Here that is the Node.js
process, the PostgreSQL database and the optional Redis store. It is not the same as a Docker
container, although the local setup uses Docker.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules used on these pages

1. Every element has a name, a type in brackets, a technology (containers and components) and a
   one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol or technology.
3. Every diagram has a heading that gives its level and scope.
4. Each diagram shows at most about 15 to 20 elements.
5. The same name is used on every level, in arc42, in the ADRs and in the RTM. The names are
   listed under [Level 1](01-system-context.md#elements).
6. Only what the code or configuration shows is drawn. Platform behaviour that the code does not
   call directly is not drawn.
