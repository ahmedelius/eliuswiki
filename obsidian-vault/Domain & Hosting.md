---
title: Domain & hosting — elius.eu.org
tags: [domain, dns, hosting]
---

# Domain & hosting

The site uses the **free** domain **`elius.eu.org`** from [EU.org](https://nic.eu.org/). Hosting is free on GitHub Pages. Total cost: **$0**.

> [!info] Current status
> `elius.eu.org` has **not been requested yet** — the repo and GitHub Pages are already configured for it. The site is unreachable until the EU.org request is approved and the DNS records below are added.

## Already done (in GitHub)

- GitHub Pages enabled on `ahmedelius/eliuswiki` (branch `main`, root folder).
- `CNAME` = `elius.eu.org`; the Pages custom domain is set to `elius.eu.org`.
- All site URLs (canonical, Open Graph, sitemap, robots, search index) point to `https://elius.eu.org`.

## Step 1 — Get free DNS hosting (5 min)

EU.org only delegates the domain (NS records); it does **not** host DNS. Use a free DNS provider:

- **Cloudflare** (recommended): sign up free → **Add a site** → enter `elius.eu.org` → choose the **Free** plan → copy the two nameservers it shows (like `xxx.ns.cloudflare.com` and `yyy.ns.cloudflare.com`).
- Alternative: **ClouDNS** free zone (`ns1–ns4.cloudns.net`), or **Hurricane Electric FreeDNS** (`dns.he.net`).

## Step 2 — Request the domain at EU.org

1. Go to **https://nic.eu.org/arf/** and click **Register**; confirm the email.
2. Log in → **New domain**.
3. Domain: `elius.eu.org` (5 characters — EU.org auto-accepts names of 4+ characters).
4. **Name servers**: enter the nameservers from Step 1 (all fields).
5. Add a short English description (e.g. "Personal encyclopedia website").
6. Agree to the policy and **Submit**.
7. Wait for the confirmation email — human review usually takes **a few days to a few weeks** (`elius.eu.org` is a direct EU.org subdomain, so approval is at the manager's discretion; alternatives if refused: `elius.asso.eu.org`, `elius.net.eu.org`).

## Step 3 — Add DNS records (after approval)

At your DNS host (Cloudflare: **DNS → Records**). Set every record to **DNS only (grey cloud)** — do not proxy through Cloudflare.

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `ahmedelius.github.io` |

> [!tip] Optional security step
> GitHub → **Settings → Pages → Verified domains** → add `elius.eu.org` → it gives you a `TXT` record (`_github-pages-challenge-ahmedelius`) to add at the DNS host. This stops anyone else from claiming the domain on another GitHub account.

## Step 4 — Enable HTTPS in GitHub

1. Wait until `getent hosts elius.eu.org` returns a GitHub IP (DNS propagation: minutes up to a few hours).
2. GitHub → repo → **Settings → Pages** → confirm the custom domain is `elius.eu.org`.
3. When the check passes, tick **Enforce HTTPS** (the certificate may take a few minutes up to 24 h to be issued).

## Verify

```sh
getent hosts elius.eu.org
curl -s "https://dns.google/resolve?name=elius.eu.org&type=A"
curl -s "https://dns.google/resolve?name=www.elius.eu.org&type=CNAME"
curl -sI https://elius.eu.org/
```

Success = four GitHub A records, `www` CNAME → `ahmedelius.github.io`, and `HTTP/2 200` from the site.
