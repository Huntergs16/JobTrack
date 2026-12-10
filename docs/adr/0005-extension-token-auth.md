# 0005. Browser extension authenticates with its own token
- Status: Accepted
- Date: 2026-12-10

## Context
A future browser extension will call the API to import jobs. It needs to authenticate as the user.

## Options
| Option | Pros | Cons |
|---|---|---|
| Reuse the web app's browser session (cookies) | Simple; user logs in once | Couples extension to web cookies; cross-origin cookie rules are fragile; can't revoke separately |
| Dedicated extension token | Independently revocable; scoped permissions; standard pattern for API clients | More to build: issuance, storage, expiry, revocation |

## Decision
The extension gets its own token, issued by the API.

## Consequences
- + Revoke the extension without logging out the web app; can limit the token's scope (e.g. "create application" only).
- − Need: token issuance flow, secure storage in the extension, expiry/refresh, revocation list.
- Web app uses cookie sessions instead (ADR-0007).

## Storage (decided 2026-12-10)
Extension tokens are stored like web sessions (ADR-0007): a random token is shown to the user once, and only its **hash** is saved in the database. Revoking = deleting the row. Creating a token requires re-entering the password.
