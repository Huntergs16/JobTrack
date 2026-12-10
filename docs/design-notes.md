# Design Notes — Conflicts & the Questions That Exposed Them

The goal of this file is to build the skill of *spotting* design problems. Each entry records a tension, the question that surfaced it, and a reusable lesson.

---

## Resolved

### T1. Personal-use scope vs. a heavy architecture
- **Tension:** Original plan had a monorepo, separate API, Docker, and AWS — a lot of infrastructure for one user.
- **Question that exposed it:** "Who is this for, and how many of them?"
- **Resolution:** Kept the separate API deliberately, for learning and for a future second client (ADR-0001).
- **Lesson:** Complexity is fine *if you can name the reason*. "For learning" is a valid reason — but write it down so you don't mistake it for a technical necessity later.

### T2. Data looks public, but the association is sensitive
- **Tension:** Recruiter names and job postings are public, so the data seemed low-risk.
- **Question that exposed it:** "Would a leak embarrass you, or harm you or others?"
- **Resolution:** Data classified as sensitive. The risk is *linkage* — public facts + a user identity = private information.
- **Lesson:** Evaluate sensitivity of data **in combination**, not per field. Aggregation and linkage create privacy risk from individually public facts.

### T3. Security ranked last vs. sensitive data shared with others
- **Tension:** Learning priority puts security 4th, but requirement Q5 says data is sensitive and friends/family will use it.
- **Question that exposed it:** Cross-checking the priority ranking against the data-sensitivity answer.
- **Resolution:** Security *baseline* from day one (see requirements.md); security *depth* (pen-testing, hardening) comes later.
- **Lesson:** Learning priorities and system requirements are different things. **Always cross-check answers against each other** — contradictions between requirements are where the real design work is.

### T4. "Only send public data to AI" still leaks intent
- **Tension:** Job-posting text is public, but sending it to an AI provider reveals *which* jobs this user is looking at.
- **Question that exposed it:** "What does the *act* of sending this data reveal, beyond its content?"
- **Resolution:** Accepted as a conscious tradeoff. Revisit when choosing an AI provider (check its data retention / training policy).
- **Lesson:** Metadata and behavior leak information too. Ask what an observer learns from *the request itself*.

### T5. Express + serverless is a compromise
- **Tension:** Express is designed as a long-running server; Lambda starts per request. Express runs on Lambda via an adapter, but the whole app (and Prisma) initializes on every cold start.
- **Question that exposed it:** "Do these two choices (ADR-0001, ADR-0002) assume the same runtime model?"
- **Resolution:** Accepted — cold starts are OK per Q4. Keep the Express app small and lazy-load heavy modules.
- **Lesson:** Check each new decision against **every previous decision**, not just the requirements. Technologies carry assumptions (long-running vs. per-request, stateful vs. stateless).

### T6. Database is the cost bottleneck
- **Tension:** Serverless compute is ~$0, but managed Postgres on AWS (RDS ~$15+/mo) consumes the whole budget.
- **Question that exposed it:** "What does each component cost when the app is *idle*?"
- **Resolution:** Serverless Postgres outside AWS (ADR-0003); hybrid accepted.
- **Lesson:** For low-traffic apps, **idle cost** matters more than per-request cost. Find the component that can't scale to zero.

### T7. Neon vs. Supabase (was O3)
- **Tension:** Supabase offers more features for free, which looks like a better deal.
- **Question that exposed it:** "Which of these features would we actually use — and do any of them overlap with decisions we've already made?"
- **Resolution:** Neon (ADR-0003). Supabase's built-in auth overlaps with our own Express auth (ADR-0001); unused auth is extra attack surface. Supabase's free tier also pauses after a week of inactivity and needs a manual restore, while Neon scales to zero and wakes automatically.
- **Lesson:** More features isn't better. **Unused features are cost, complexity, and attack surface.** Also check *how* a free tier behaves when idle, not just its price.

### T8. Next.js server features vs. a separate API (was O6)
- **Tension:** Next.js is usually hosted with a server, but our data comes from a separate API, so the frontend may never need one.
- **Question that exposed it:** "What does the frontend actually need to do on a server that the browser can't?"
- **Resolution:** Static export to S3 + CloudFront (ADR-0004). Gives up SSR, server actions, and middleware — none needed for a private, API-driven app.
- **Lesson:** A framework's default deployment model isn't a requirement. Earlier decisions (ADR-0001) can remove the need for features you'd otherwise pay for.

### T9. Cross-origin cookies (was O4)
- **Tension:** Frontend on CloudFront and API on API Gateway would get unrelated default domains, which makes cookie-based login fragile.
- **Question that exposed it:** "Where does each piece live, and can the browser treat them as the same site?"
- **Resolution:** Buy a domain (ADR-0006) and serve `app.<domain>` and `api.<domain>` — same site, so cookies work with `SameSite` protections.
- **Lesson:** Domain layout is an architecture decision, not a deployment detail. It directly shapes your auth design.

### T10. Registration vs. DNS hosting
- **Tension:** Comparing registrar prices looked like a single choice.
- **Question that exposed it:** "What am I actually paying for each year?"
- **Resolution:** Route 53 for both (ADR-0006): ~$21/yr vs ~$10.50 at Cloudflare. The extra ~$10/yr buys alias records, automatic ACM certificate validation, and everything in one place for Terraform later.
- **Lesson:** Registering a domain and hosting its DNS are **separate services** that can come from different providers. Price them separately.

### T11. WHOIS exposes the owner
- **Tension:** Domain registration publishes owner contact details by default — the same linkage risk as T2.
- **Question that exposed it:** "What public records does this decision create about me?"
- **Resolution:** Keep Route 53 privacy protection enabled; don't put a real name in the domain.
- **Lesson:** Infrastructure choices create public records too (WHOIS, certificate transparency logs, DNS names). Apply the threat model to infrastructure, not just app data.

### T12. Cookies vs. tokens for the web app (was O5)
- **Tension:** Using tokens everywhere would mean one auth mechanism for web and extension — simpler on paper.
- **Question that exposed it:** "If an attacker gets a script running in the page, what can it steal?"
- **Resolution:** `HttpOnly` cookies for web (unreadable by scripts), separate token for the extension (ADR-0005, ADR-0007). CSRF handled with `SameSite=Lax` + `Origin` checks.
- **Lesson:** Different clients have different threat models. **"One mechanism everywhere" is not automatically simpler if it weakens the most-used client.** Every defense shifts risk somewhere: cookies trade XSS risk for CSRF risk, which is easier to defend.

### T13. Deferring password reset vs. inviting others
- **Tension:** Reset is deferred from the MVP, but without it a forgotten password = permanent lockout.
- **Question that exposed it:** "What happens on the worst day for this feature's absence?"
- **Resolution:** Acceptable while the owner is the only user (manual admin script). Added to **launch requirements** in requirements.md.
- **Lesson:** "Defer" needs a trigger. Write down *when* a deferred feature becomes mandatory, or it quietly ships missing.

### T14. JWTs vs. database sessions
- **Tension:** JWTs are the popular default and avoid a DB lookup per request.
- **Question that exposed it:** "Does this system have the problem JWTs solve — and can it live with their weakness (no revocation)?"
- **Resolution:** Database sessions (ADR-0007). Requirements need revocation ("log out everywhere", sensitive data), and most requests hit Neon anyway, so the saved lookup is negligible. Session IDs stored hashed.
- **Lesson:** Popular ≠ right for you. Big systems use JWTs because of scale across many services. **Ask whether your system has the problem a technology was designed to solve.**

### T15. Invite codes: bearer secret vs. bound to a person
- **Tension:** An unbound invite code works for anyone who obtains it — forwarded messages, screenshots.
- **Question that exposed it:** "If this secret leaks, who can use it?"
- **Resolution:** Codes are bound to an email, single-use, 7-day expiry, stored hashed (ADR-0008).
- **Lesson:** For any secret, define its **scope** (who), **lifetime** (how long), and **uses** (how many). Same three questions apply to sessions, API tokens, and invite codes.

### T16. Checking for breached passwords without leaking them
- **Tension:** Checking a password against a third-party breach database sounds like sending the password to a third party.
- **Question that exposed it:** "What exactly leaves our server?" (same lens as T4)
- **Resolution:** HIBP range API with k-anonymity — only a 5-character hash prefix is sent; matching happens locally.
- **Lesson:** "Use a third party" vs. "keep it private" is often a false choice. Look for protocols designed to share *just enough*.

### T17. Lockout can be weaponized
- **Tension:** Locking an account after N failures stops guessing — but lets anyone lock out a real user, and there's no self-service reset yet (T13).
- **Question that exposed it:** "How could an attacker use this defense *against* a legitimate user?"
- **Resolution:** Soft lockout with escalating delays (ADR-0008).
- **Lesson:** **Every defense is also a mechanism an attacker can trigger.** Ask how each control can be abused, not just whether it blocks the attack.

### T18. Serverless has no memory between requests
- **Tension:** Standard Express rate limiters keep counters in memory; on Lambda each instance has its own short-lived memory, so limits silently don't work.
- **Question that exposed it:** "Where does this state live, and does every instance see the same copy?"
- **Resolution:** Store counters in Neon (WAF rejected for cost).
- **Lesson:** With serverless (ADR-0002), **anything that must be remembered across requests needs an external store**: sessions, rate limits, caches. A library that "works" locally can fail silently in production.

---

## Open — new questions created by recent decisions

### O1. Avoid putting Lambda in a VPC (hidden NAT cost)
- **Why it matters:** If the Lambda runs inside a VPC and needs internet access (to reach Neon/Supabase or an AI API), it needs a NAT Gateway — about **$32/month**, over budget.
- **Likely answer:** Run Lambda outside a VPC; connect to the DB over the public internet with TLS and strong credentials.
- **Lesson:** Networking is a common source of surprise cloud costs. Always price the network path, not just the compute.

### O2. Database connections from serverless
- **Why it matters:** Each Lambda instance opens its own DB connections; a burst can exhaust Postgres's connection limit.
- **Likely answer:** Use the provider's connection pooler (e.g. Neon's pooled endpoint).
- **Lesson:** Serverless compute + traditional database = ask "who manages connections?"

### O8. Data model review
- Auth decisions add four tables: `Session`, `ExtensionToken`, `InviteCode`, `LoginAttempt`. Review the full Prisma schema against requirements and the threat model.

### O7. Product name / domain name
- Not blocking — the domain only appears in config (CORS, certificate, extension API URL). "JobTrack" is the working name. Decide before deployment.
