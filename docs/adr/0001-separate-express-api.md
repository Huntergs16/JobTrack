# 0001. Separate Express API
- Status: Accepted
- Date: 2026-12-10

## Context
Next.js can serve API routes itself, which would mean a single deployable app. A browser extension is planned as a second client.

## Options
| Option | Pros | Cons |
|---|---|---|
| Merge API into Next.js | One deploy, cheaper, simpler | Less to learn about service design; API tied to the web app |
| Separate Express API | Clean API boundary usable by any client (web, extension); teaches API design and service communication | Two deployables, CORS, more infrastructure |

## Decision
Separate Express API (`apps/api`).

## Consequences
- + The extension and web app consume the same API.
- + Learning value: API contracts, CORS, inter-service auth.
- − Two things to deploy and keep in sync. Shared types live in `packages/shared`.
- − Creates design-notes O4 (cross-origin) and T5 (Express on serverless).
