# 0004. Host the Next.js frontend on AWS
- Status: Accepted — S3 + CloudFront static export (design-notes T8)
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
Static export (`output: 'export'` in Next.js), hosted in a private S3 bucket behind CloudFront.

All data comes from the separate API (ADR-0001), so the frontend never needs its own server. The browser loads static HTML/JS, then calls the API.

## Consequences
- + Costs pennies/month; nothing to patch; teaches CDN, caching, HTTPS certificates, DNS.
- − No server-side rendering (irrelevant: private app, no SEO needs).
- − No Next.js server actions, middleware, or API routes. Auth checks happen in the API, not the frontend.
- Served at `app.<domain>` (ADR-0006).
- Security: S3 bucket stays private; only CloudFront can read it (Origin Access Control).
