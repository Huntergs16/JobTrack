# 0007. Web login: database-backed sessions in HttpOnly cookies
- Status: Accepted
- Date: 2026-12-10

## Context
The web app needs to know which user is making each request. Data is sensitive (requirements Q5), and users should be able to log out everywhere. Frontend and API share a site via `app.`/`api.` subdomains (ADR-0006).

## Decision 1 — Where the credential lives: cookie, not browser storage
| Option | Pros | Cons |
|---|---|---|
| Token in localStorage, sent in a header | Same mechanism as the extension | Any injected script (XSS, compromised npm package) can read and exfiltrate it |
| **`HttpOnly` cookie** | Invisible to JavaScript; browser handles storage and sending | Needs CSRF protection |

**Chosen: cookie** with `HttpOnly`, `Secure`, `SameSite=Lax`, scoped to the shared parent domain. CSRF is handled by `SameSite` plus checking the `Origin` header on state-changing requests.

## Decision 2 — What the cookie contains: session ID, not a JWT
| Option | Pros | Cons |
|---|---|---|
| **Database session** (random ID → `Session` row) | Instant revocation; "log out everywhere"; no signing secret that can forge any user | One indexed DB lookup per request |
| Stateless JWT | No DB lookup; scales across many services | Can't revoke until expiry; leaked signing secret = forge any user; revocation workaround (refresh tokens) reintroduces a DB lookup |

**Chosen: database sessions.** Most requests already query Neon, so one more indexed lookup is cheap. JWTs solve a scale problem this system doesn't have (design-notes T14).

## Decision 3 — Session lifetime
- **Sliding 30-day idle timeout:** each request extends expiry.
- **90-day absolute timeout:** must log in again regardless of activity.
- **Re-authentication** (enter password again) for sensitive actions: change password, create extension token, delete account.

| App type | Typical session |
|---|---|
| Banking | 5–15 min idle |
| Work tools | Days to weeks |
| Gmail / GitHub / social | Weeks to months + re-auth for sensitive actions |

## Implementation notes
- Session ID: 256-bit cryptographically random value.
- Store only a **hash** of the session ID in the database (like passwords), so a DB leak doesn't yield usable sessions.
- Rotate the session ID on login and on privilege changes (prevents session fixation).
- `Session` table: `id (hash)`, `userId`, `createdAt`, `expiresAt`, `absoluteExpiresAt`, `lastUsedAt`, optional user-agent for a "your sessions" list.

## Consequences
- + Instant logout, "log out everywhere", and admin revocation.
- + XSS can't steal the session.
- − A DB lookup on every authenticated request; expired sessions need periodic cleanup.
- − Must implement CSRF origin checks correctly.
