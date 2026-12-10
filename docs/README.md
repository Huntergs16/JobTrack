# JobTrack Design Docs

| Doc | Purpose |
|---|---|
| [requirements.md](requirements.md) | What the system must do and the constraints it must live within |
| [design-notes.md](design-notes.md) | Conflicts found during design, the questions that exposed them, and the lessons |
| [adr/](adr/) | Architecture Decision Records — one per significant decision |

## ADR index

| # | Decision | Status |
|---|---|---|
| [0001](adr/0001-separate-express-api.md) | Separate Express API (not merged into Next.js) | Accepted |
| [0002](adr/0002-serverless-compute.md) | Serverless compute (AWS Lambda) for the API | Accepted |
| [0003](adr/0003-serverless-postgres.md) | Serverless Postgres provider outside AWS | Accepted — Neon |
| [0004](adr/0004-frontend-on-aws.md) | Host the Next.js frontend on AWS | Accepted — S3 + CloudFront |
| [0005](adr/0005-extension-token-auth.md) | Browser extension authenticates with its own token | Accepted |
| [0006](adr/0006-domain-route53.md) | Custom domain on Route 53 (`app.` / `api.`) | Accepted (name TBD) |
| [0007](adr/0007-web-session-auth.md) | Web login: DB-backed sessions in HttpOnly cookies | Accepted |
| [0008](adr/0008-account-security.md) | Invite codes, NIST password policy, soft lockout | Accepted |

## ADR template

```markdown
# NNNN. Title
- Status: Proposed | Accepted | Superseded by NNNN
- Date: YYYY-MM-DD

## Context        — what forces are at play (requirements, constraints)
## Options        — what was considered, with pros/cons
## Decision       — what we chose
## Consequences   — what we gain, what we give up, what new questions this creates
```
