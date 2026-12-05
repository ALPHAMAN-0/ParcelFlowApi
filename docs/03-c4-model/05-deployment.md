# C4 deployment view: where the containers run

This is a supplementary view. It shows two setups. The first is the local setup that the repository
configures (`docker-compose.yml`, npm scripts). The second is the hosted setup that
`docs/architecture.md` section 9 describes. The hosted setup is not configured in this repository, so
it is shown as documented, not verified.

## Local development

```mermaid
flowchart TB
    subgraph devMachine ["Developer machine [Deployment node: macOS, Linux or Windows with Docker]"]
        apiL["<b>API Server</b><br/>[Container: Node.js 22]<br/>Started with npm run dev or npm start"]
        subgraph dockerNode ["Docker Compose [Deployment node: docker compose]"]
            dbL[("<b>PostgreSQL database</b><br/>[Container: postgres:16-alpine]<br/>Named volume for data")]
            redisL[("<b>Redis rate-limit store</b><br/>[Container: redis:7-alpine]<br/>No volume; counters are disposable")]
        end
    end

    apiL -->|"Reads and writes using<br/>[SQL, DATABASE_URL]"| dbL
    apiL -.->|"Keeps counters using<br/>[Redis protocol, REDIS_URL, optional]"| redisL

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class apiL,dbL,redisL c4container
    style devMachine fill:none,stroke:#444444
    style dockerNode fill:none,stroke:#444444
```

## Hosted setup (documented, not configured in this repository)

```mermaid
flowchart LR
    client["<b>Client</b><br/>[External System]"]
    subgraph render ["Render [Deployment node: web service, documented]"]
        webH["<b>API Server</b><br/>[Container: node src/server.js]<br/>Port from PORT"]
    end
    subgraph neon ["Neon [Deployment node: hosted PostgreSQL, documented]"]
        pooled[("<b>PostgreSQL database, pooled endpoint</b><br/>[Container: PostgreSQL 16]<br/>Runtime queries")]
        direct[("<b>PostgreSQL database, direct endpoint</b><br/>[Container: PostgreSQL 16]<br/>Migrations only")]
    end
    upstash[("<b>Redis rate-limit store</b><br/>[Container: Redis, Upstash, documented]<br/>Optional")]

    client -->|"Calls the API<br/>[HTTPS, JSON]"| webH
    webH -->|"Runs queries using<br/>[DATABASE_URL, TLS]"| pooled
    webH -.->|"Keeps counters using<br/>[REDIS_URL, optional]"| upstash
    direct -.->|"Used by migrations run with<br/>[DIRECT_URL]"| pooled

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class webH,pooled,direct c4container
    class client,upstash c4external
    style render fill:none,stroke:#444444
    style neon fill:none,stroke:#444444
```

The hosted services are named only in `docs/architecture.md` section 9 and in `src/server.js`
(which refers to the platform-set `PORT`). Production hosting details are therefore not verified
here. The database URLs in the diagram are environment variable names only; no values are stored in the
docs.

## Environments

| Environment | Where | How it is reached | Source |
|-------------|-------|-------------------|--------|
| Local | Developer machine with Docker | `http://localhost:3000` by default (`PORT`) | `docker-compose.yml`, `package.json` |
| Hosted | Render web service (documented) | Address set by the host (not in the repository) | `docs/architecture.md` section 9 |

**Evidence:** `docker-compose.yml`, `package.json`, `src/server.js`, `src/config/env.js`,
`prisma/schema.prisma`, `docs/architecture.md` section 9.
