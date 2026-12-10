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

### O3. Neon vs. Supabase
- Neon: pure Postgres, scale-to-zero, branching. Supabase: Postgres plus auth/storage/APIs we don't plan to use.
- To decide in ADR-0003.

### O4. Frontend and API on different origins
- **Why it matters:** If the web app and API live on different domains, cookies and CORS get complicated (SameSite rules, CSRF).
- **Question to answer:** Serve both under one domain (e.g. `app.example.com` and `api.example.com`, or a single CloudFront with path routing)?

### O5. Web session vs. extension token
- The web app and the extension will authenticate differently (ADR-0005). Need to decide: cookie session for web + bearer token for extension, or tokens for both?
- Extension token questions: where it's stored, how it expires, how it's revoked.

### O6. Amplify vs. S3 + CloudFront for the frontend
- Amplify: supports Next.js server features, easier. S3 + CloudFront: static export only, cheaper, more to learn.
- Depends on whether the frontend needs server-side rendering — since the API is separate, it may not.
