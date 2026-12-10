# 0008. Account creation, password policy, and brute-force protection
- Status: Accepted
- Date: 2026-12-10

## Context
Invite-only for friends & family (requirements Q1). Data is sensitive (Q5). API runs on Lambda (ADR-0002), so no in-memory state survives between requests. Budget < $15/month.

## Decision 1 — Account creation: invite codes tied to an email
| Option | Pros | Cons |
|---|---|---|
| Open sign-up + email allowlist | No codes to manage | Allowlist must be edited for every new user |
| **Invite codes** | Owner controls who joins; no email service needed | Owner sends codes manually |
| Invite emails | Smoothest for invitees | Requires an email service (SES) now |

**Chosen: invite codes.**
- Bound to one email address — sign-up must use that email.
- Single-use; expires after 7 days.
- Stored **hashed** (same pattern as sessions and extension tokens).

## Decision 2 — Password policy (NIST SP 800-63B)
- Minimum 12 characters; allow long passphrases (up to at least 64).
- No forced complexity rules, no forced periodic rotation.
- Reject passwords found in breach corpora via the **Have I Been Pwned range API** (k-anonymity: only the first 5 hex chars of the SHA-1 hash leave the server).
- Hash with argon2id.

| Breach-check option | Pros | Cons |
|---|---|---|
| **HIBP API** | Very large, up-to-date corpus; password never leaves server | Third-party call at sign-up/password change; reveals timing of sign-ups |
| Offline list | No third party | Small coverage; list goes stale |

## Decision 3 — Brute-force protection: soft lockout with counters in Neon
| Option | Pros | Cons |
|---|---|---|
| Rate limiting only | No lockouts | Botnets bypass per-IP limits |
| Hard lockout | Hard stop | Attacker can lock out a real user on purpose; no self-service recovery yet |
| **Soft lockout (escalating delay)** | Guessing becomes impractical; attacker can only delay, not lock out | Most logic to build |

**Chosen: soft lockout.** Delay grows with consecutive failures per account and per IP (e.g. 5 → 1 min, 10 → 15 min); success resets the account counter.

| Counter storage | Pros | Cons |
|---|---|---|
| In-memory (typical Express limiter) | Simple | **Doesn't work on Lambda** — each instance has separate, short-lived memory |
| **Neon table** | Free; consistent across instances | A DB write per failed login |
| AWS WAF | Purpose-built, edge-level | ~$6+/month (40% of budget) |

## Implementation notes
- Login failures return one generic message ("Invalid email or password") and take similar time whether or not the email exists — prevents **account enumeration**.
- Count failures for non-existent emails too, so behavior doesn't reveal which accounts exist.
- Shared helper for generating, hashing, and verifying secure random tokens (sessions, extension tokens, invite codes). **Candidate for the owner to write by hand.**

## Consequences
- New tables needed: `InviteCode`, `LoginAttempt` (plus `Session` and `ExtensionToken` from ADR-0005/0007) — handled in the data model review.
- Inviting someone is manual until an email service exists (which password reset will require anyway).
