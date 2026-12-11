# Glossary

Plain-language definitions of terms used in the design docs. Analogy first, detail second.

## Hosting & infrastructure

| Term | What it is |
|---|---|
| **AWS** | Amazon Web Services — rentable computers, storage, and networking. You pay for what you use. |
| **S3** | AWS file storage. Like Dropbox for programs: you upload files ("objects") into folders ("buckets"). We store the frontend's built HTML/JS/CSS files here. Costs pennies. |
| **CloudFront** | AWS's CDN (content delivery network): copies of your files cached on servers around the world, so pages load fast. Also handles HTTPS. Sits in front of S3. |
| **Lambda** | AWS "serverless" compute: you upload code, AWS runs it only when a request arrives, and you pay per request. No server running 24/7. |
| **Instance (Lambda)** | One running copy of your code. AWS starts more copies when traffic increases and deletes idle ones. Each copy has its **own memory**. |
| **Cold start** | The delay when AWS has to start a fresh instance because none is running (~0.5–2s). |
| **API Gateway** | The front door for the API: receives HTTPS requests at `api.<domain>` and hands them to Lambda. |
| **Route 53** | AWS's DNS service and domain registrar. |
| **DNS** | The internet's phone book: turns `app.example.com` into the address of a server. |
| **Domain registrar** | The company you buy/rent a domain name from. Separate from DNS hosting. |
| **ACM** | AWS Certificate Manager — free HTTPS certificates. |
| **WHOIS** | Public database of who owns each domain. Privacy protection hides your details. |
| **WAF** | Web Application Firewall — filters malicious traffic before it reaches your app. Rejected for cost. |

## Networking

| Term | What it is |
|---|---|
| **VPC** | Virtual Private Cloud — your own private, walled-off network inside AWS. Things inside it can't reach the internet, and the internet can't reach them, unless you add a door. |
| **NAT Gateway** | A paid "exit door" that lets things inside a VPC make **outgoing** internet requests (e.g. Lambda → Neon). ~$32/month even when idle — why we keep Lambda out of a VPC. |
| **Origin / same-site** | The domain a page or request comes from. `app.example.com` and `api.example.com` are the **same site** (same parent domain), which keeps cookies simple. |
| **CORS** | Browser rules for when a page on one origin may call an API on another. |

## Database

| Term | What it is |
|---|---|
| **PostgreSQL (Postgres)** | The database engine — stores our users, applications, notes, etc. in tables. |
| **Neon** | A company that hosts Postgres for you, "serverless" style: it shuts down when idle (costs $0) and wakes up in ~1s when a request comes in. Lives outside AWS. |
| **RDS** | AWS's hosted Postgres. Always-on, so ~$15+/month. Rejected for cost. |
| **Prisma** | The library our Express code uses to talk to Postgres in TypeScript. Also manages schema changes (migrations). |
| **Connection pooler** | A middleman that shares a small number of database connections among many Lambda instances, so the DB isn't overwhelmed. |
| **Index** | A lookup structure that makes finding rows fast — like a book's index. |

## Auth & security

| Term | What it is |
|---|---|
| **Session** | The server's record that "this browser is logged in as user X." |
| **Session ID** | The random value in the cookie that points to that record. Whoever holds it is logged in. |
| **Cookie** | Small value the browser stores and automatically sends with each request to the matching site. |
| **HttpOnly** | Cookie flag: JavaScript can't read it, so injected scripts can't steal it. |
| **Hash** | A one-way scramble: easy to compute from the input, practically impossible to reverse. Stored instead of passwords/session IDs so a DB leak doesn't reveal usable values. |
| **JWT** | JSON Web Token — a self-contained, signed login token the server verifies without a DB lookup. Can't be revoked before it expires. |
| **Signing secret** | The key used to sign JWTs. If leaked, an attacker can create tokens for any user. |
| **XSS** | Cross-site scripting — attacker gets their JavaScript to run in your page. |
| **CSRF** | Cross-site request forgery — another site tricks your browser into sending a request to our API with your cookie attached. |
| **SameSite** | Cookie flag limiting when the browser sends the cookie from other sites. Main CSRF defense. |
| **IDOR** | Insecure direct object reference — user A reads user B's data by changing an ID in a URL. |
| **Account enumeration** | Learning which emails have accounts from differences in error messages or response time. |
| **Soft lockout** | Increasing delays after failed logins, instead of locking the account. |
| **HIBP** | Have I Been Pwned — a database of leaked passwords. |
| **k-anonymity** | Sending only part of a value (first 5 chars of a hash) so the receiver can't tell which exact value you have. |
| **argon2id** | A modern, deliberately slow password-hashing algorithm. |
| **NIST** | US standards agency; publishes the password guidance we follow. |
