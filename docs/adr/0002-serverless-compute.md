# 0002. Serverless compute (AWS Lambda) for the API
- Status: Accepted
- Date: 2026-12-10

## Context
Budget < $15/month. Single user initially. Short downtime and cold starts acceptable.

## Options
| Option | Pros | Cons |
|---|---|---|
| Small always-on server (Lightsail/EC2, ~$5–10/mo) | Simple mental model; Express runs natively; no cold starts | Fixed cost when idle; you patch the OS |
| Serverless (Lambda + API Gateway) | ~$0 at this traffic; no servers to patch; scales automatically | Cold starts; Express needs an adapter; more AWS concepts |

## Decision
AWS Lambda behind API Gateway, running the Express app via an adapter.

## Consequences
- + Near-zero compute cost.
- − Cold starts (accepted, see design-notes T5).
- − Must avoid a VPC + NAT Gateway (design-notes O1) and handle DB connection pooling (O2).
- Revisit if users grow or cold starts become annoying — the Express app can move to a container with no code changes.
