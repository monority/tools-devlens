# DevLens

A monorepo for website analysis. It provides a Next.js application, a Node.js worker for background jobs, and packages for crawling, technology detection, and result storage.

## What it does

- Crawls a website with SSRF guards for localhost, private IPs, link-local addresses, and IPv6.
- Detects 29 technologies with evidence, explainability, and provenance.
- Stores scan results in PostgreSQL through Drizzle, with an in-memory repository for tests.
- Runs long jobs in a separate worker process.
- Keeps domain logic in a framework-independent core package.

## Requirements

Node.js 20 or later and pnpm 11 or later. The `packageManager` field is intentionally omitted because the standalone pnpm binary rejects its own version against that field.

## Install

```bash
pnpm install
```

## Usage

```bash
# Start web app and worker
pnpm dev

# Start only one process
pnpm dev:web
pnpm dev:worker
```

The web app runs on `http://localhost:3000`.

```bash
pnpm build       # Build all packages and apps
pnpm lint        # ESLint and Prettier checks
pnpm typecheck   # TypeScript across all packages
pnpm test        # Vitest suites
pnpm check       # lint + typecheck + test
```

## Architecture

The repository is a modular monolith with a separate worker. The web app handles HTTP requests and rendering; the worker handles crawling, detection, and analysis. Shared domain logic lives in `@devlens/core`, which has no dependency on React, Next.js, databases, or Node-specific infrastructure.

| Package | Responsibility |
|---|---|
| `@devlens/core` | Pure domain layer |
| `@devlens/analyzer` | Reserved stub |
| `@devlens/crawler` | Website crawling with SSRF guard |
| `@devlens/detectors` | Technology detectors, 29-technology catalog |
| `@devlens/database` | PostgreSQL and Drizzle adapter |
| `@devlens/validation` | Reserved stub |
| `@devlens/config` | Reserved stub |

Architecture notes and decisions are in `docs/architecture/` and `docs/decisions/`.

## Status

Implemented: domain layer, crawler, detectors, PostgreSQL persistence, Next.js web application, worker, Vitest suites, and CI.

Not implemented: analyzer, validation, config, authentication, and billing. Playwright is configured but has no end-to-end tests yet.

## License

No license file is included in this repository.
