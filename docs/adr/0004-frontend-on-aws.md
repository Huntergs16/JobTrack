# 0004. Host the Next.js frontend on AWS
- Status: Accepted (service choice pending — design-notes O6)
- Date: 2026-12-10

## Context
Vercel is the easiest Next.js host, but AWS experience is a learning goal.

## Options
| Option | Pros | Cons |
|---|---|---|
| Vercel | Free tier, zero config | Not AWS |
| AWS Amplify Hosting | Supports Next.js server features; simple | Less control; AWS-specific abstraction |
| S3 + CloudFront (static export) | Very cheap; teaches CDN, caching, DNS | Static only — no server-side rendering |

## Decision
Host on AWS. Specific service to be chosen.

## Consequences
- Choice depends on whether the frontend needs server rendering. Since all data comes from the separate API, a static export may be enough.
- Domain layout affects cookies/CORS (design-notes O4).
