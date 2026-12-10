# 0006. Custom domain, registered and hosted on Route 53
- Status: Accepted (name TBD — design-notes O7)
- Date: 2026-12-10

## Context
The frontend (CloudFront) and API (API Gateway) would otherwise get unrelated AWS default domains. Cross-site cookies are fragile and blocked by many browsers, which complicates login (design-notes T9).

## Options
| Option | ~Cost/yr (.com) | Pros | Cons |
|---|---|---|---|
| No domain (AWS defaults) | $0 | Free | Cross-site cookies; ugly URLs |
| Route 53 (registration + DNS) | ~$21 (~$15 + $6 hosted zone) | Alias records to CloudFront/API Gateway; automatic ACM validation; all in AWS for Terraform | ~$10/yr more |
| Cloudflare registrar + DNS | ~$10.50 | At-cost pricing; free DNS | Separate provider to configure |
| Namecheap | ~$7 first year, ~$17 renewal | Cheap first year | Renewal price jump |

Prices are approximate; check current rates.

## Decision
Buy a domain through Route 53 and host its DNS there.

Layout:
- `app.<domain>` → CloudFront (frontend)
- `api.<domain>` → API Gateway (Express on Lambda)

## Consequences
- + Same site for frontend and API: cookies work with `SameSite` protections.
- + Free TLS certificates via ACM, validated automatically.
- − ~$1.75/month of the $15 budget.
- Security: keep WHOIS privacy protection on; don't use a real name in the domain (design-notes T11).
