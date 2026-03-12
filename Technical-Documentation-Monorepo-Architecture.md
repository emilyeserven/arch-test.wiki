> **Audience:** Backend developer responsible for Python, Redis, and PostgreSQL.
> **Purpose:** Part 1 is context for engineers. Part 2 is a structured spec that a Claude instance will use to plan and build PRs.

---

# Part 1: Context for Engineers

## Decisions Made

- **Monorepo orchestration:** Make (with potential migration path to Nx later)
- **TypeScript package management:** pnpm workspaces
- **Infrastructure services:** docker-compose (Postgres, Redis)
- **Toolchain versioning:** mise with `.tool-versions`
- **Python packaging:** pyproject.toml per package, pip/uv for deps

## Why Make (Not Nx/Bazel/etc.)

We evaluated Nx, Turborepo, Bazel, Pants, and Moon. Summary:

- Most are JS/TS-first with community-maintained Python plugins
- Bazel has strong polyglot support but steep learning curve and painful database integration
- Make treats all languages equally, has zero setup overhead, and is universally understood
- Migration path to Nx exists if we outgrow Make (our Makefile targets map directly to Nx project targets)
- Nx has breaking changes between major versions and moves fast, and I just don't feel like dealing with that - EES

## Architecture Overview

```
monorepo/
├── Makefile                  # root orchestrator — all tasks start here
├── docker-compose.yml        # Postgres, Redis containers
├── pnpm-workspace.yaml       # TS workspace config
├── package.json              # root JS/TS config
├── pnpm-lock.yaml            # TS dependency lockfile
├── packages/
│   ├── api/                  # Python — FastAPI backend (YOUR DOMAIN)
│   │   ├── pyproject.toml
│   │   ├── Makefile          # Python-specific targets
│   │   └── src/
│   ├── client/                  # TS — React frontend
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── middleware/          # TS — Express/Fastify gateway
│   │   ├── package.json
│   │   └── tsconfig.json
│   └── shared-types/         # TS — shared type definitions
│       ├── package.json
│       └── tsconfig.json
├── .tool-versions            # pins Python + Node versions
└── .npmrc                    # pnpm config
```

## Ownership Boundaries

- **You own:** `packages/api/`, `docker-compose.yml` (Postgres/Redis config), Python-related root Makefile targets
- **TS developer owns:** `packages/client/`, `packages/middleware/`, `packages/shared-types/`, pnpm config
- **Shared:** root `Makefile`, `.tool-versions`, CI config

## Key Concepts (TS ↔ Python Mapping)

| TypeScript Concept | Python Equivalent | Notes |
|---|---|---|
| pnpm | pip / uv | JS/TS package manager |
| pnpm workspaces | monorepo with multiple pyproject.toml | links packages without publishing |
| package.json | pyproject.toml | project metadata + deps |
| node_modules/ | .venv/ | installed dependencies directory |
| tsconfig.json | (no equivalent) | TypeScript compiler config |
| `pnpm install` | `pip install -e ".[dev]"` | install deps |
| `pnpm run test` | `pytest` | run tests |
| `pnpm --filter api-gateway` | `cd packages/api && ...` | target a specific package |

## Your Day-to-Day Workflow

```bash
make install          # one-time setup — installs everything
make dev              # starts Postgres, Redis, and all services
make test-py          # runs Python tests only
make test             # runs all tests (Python + TS)
```

You won't need to interact with pnpm directly. The Makefile wraps everything.