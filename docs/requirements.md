# Requirements

Last updated: 2026-12-10

## Project goals (learning priorities, in order)
1. System design — choosing and justifying technologies and architecture
2. AI — managing AI-written code, and AI features in the product
3. AWS
4. Security — baseline from day one, depth later (see design-notes: T3)

## Functional requirements (MVP)
- Track job applications through statuses: SAVED → APPLIED → INTERVIEWING → OFFER / REJECTED
- Import a job posting from a URL (structured data → HTML parsing → AI extraction → manual fallback)
- Notes (recruiter/interview), follow-up dates, activity history
- Dashboard, Kanban board, search/filter
- Email + password login (sessions: ADR-0007)

## Launch requirements (must exist before anyone besides the owner uses it)
- Password reset (deferred from MVP — until then, owner uses a manual admin script; design-notes T13)

## Future (not MVP)
- Browser extension for one-click import
- Third-party sign-in (Google, etc.)
- AI suggestions: subjects/certifications to learn based on common requirements across saved postings

## Non-functional requirements

| Area | Requirement | Source answer |
|---|---|---|
| Users | Single user initially; later invite-only for friends & family. Not a public launch. | Q1 |
| Scale | ≤ 250 applications per user; handful of users | Q2 |
| Cost | < $15/month total | Q3 |
| Availability | Short downtime acceptable; cold starts acceptable | Q4 |
| Data sensitivity | **Sensitive.** Individual facts are often public, but the *association* of those facts with a user (where they're applying, who they're talking to, inferred location) must not leak. | Q5 |
| Auth | Email + password by default; extensible to third-party sign-in | Q6 |
| AI data policy | Only already-public data (job posting content) is sent to AI providers by default. User notes are sent only if the user opts in via a toggle. | Q8 |

## Security baseline (derived from data sensitivity)
- Every query is scoped to the authenticated user (no cross-user reads — IDOR prevention)
- Notes and personal data never written to logs
- Passwords hashed with a modern algorithm (argon2id or bcrypt)
- Secrets never committed; stored in a secrets manager / environment
- TLS everywhere, including API → database
