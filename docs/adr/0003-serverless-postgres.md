# 0003. Serverless Postgres provider outside AWS
- Status: Accepted (provider choice pending — design-notes O3)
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

## Consequences
- + Fits budget; Prisma schema and migrations unchanged.
- − DB is internet-reachable: requires TLS, strong credentials, ideally IP restrictions if the provider allows it.
- − Use the provider's connection pooler (design-notes O2).
- Lock-in is low: it's standard Postgres, so migrating to RDS later is a dump/restore.
