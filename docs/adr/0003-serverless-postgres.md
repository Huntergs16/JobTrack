# 0003. Serverless Postgres provider outside AWS
- Status: Accepted — provider: Neon (design-notes T7)
- Date: 2026-12-10

## Context
A managed Postgres on AWS (RDS) costs roughly the entire budget. The database is the one component that doesn't cheaply scale to zero on AWS (design-notes T6).

## Options
| Option | Pros | Cons |
|---|---|---|
| AWS RDS | All on AWS; VPC-private | ~$15+/mo; would need VPC networking from Lambda |
| Serverless Postgres (Neon / Supabase) | Free tier; scales to zero; still Postgres, so Prisma is unchanged | Outside AWS (hybrid); DB reachable over public internet |
| Self-hosted Postgres in Docker on a server | Cheap; full control | You own backups, patching, uptime |

## Decision
Serverless Postgres provider outside AWS. Hybrid architecture accepted.

**Provider: Neon.**

| | Neon | Supabase |
|---|---|---|
| What it is | Postgres only | Postgres + auth, storage, auto-generated APIs, realtime |
| Idle behavior | Scales to zero, wakes automatically in ~1s | Free tier pauses after ~1 week inactive; manual restore |
| Overlap with our design | None | Built-in auth duplicates our Express auth (ADR-0001) |
| Extras we'd use | Branching (test migrations, preview environments in CI) | — |

Supabase would be the better pick if we wanted to skip building auth and storage ourselves.

## Consequences
- + Fits budget; Prisma schema and migrations unchanged.
- − DB is internet-reachable: requires TLS, strong credentials, ideally IP restrictions if the provider allows it.
- − Use Neon's pooled connection endpoint (design-notes O2).
- − First request after idle pays a ~1s wake-up, on top of Lambda's cold start.
- Lock-in is low: it's standard Postgres, so migrating to RDS later is a dump/restore.
