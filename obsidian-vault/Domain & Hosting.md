---
title: Domain & hosting — elius.wiki
tags: [domain, dns, hosting]
---

# Domain & hosting

> [!danger] Status: not reachable
> `elius.wiki` does not resolve — DNS returns **NXDOMAIN**. The domain is **unregistered** (RDAP returns 404 for `elius.wiki` at `rdap.nic.wiki`). The site is only reachable at the domain once it is registered and its DNS is pointed at GitHub Pages.

## What is already in place

- GitHub Pages is enabled for the `ahmedelius/eliuswiki` repository.
- The repo's `CNAME` file contains `elius.wiki`.
- `https://ahmedelius.github.io/eliuswiki/` responds `301` → `http://elius.wiki/`.
- Canonical URLs, `sitemap.xml`, and Open Graph metadata already use `https://elius.wiki`.

## To make it live

1. **Register `elius.wiki`** — it appears to be available. Registrars: [Porkbun](https://porkbun.com), [Cloudflare Registrar](https://www.cloudflare.com/products/registrar/), [Namecheap](https://www.namecheap.com). (.wiki domains are typically ~$10–25/year; confirm at checkout.)
2. **Add DNS records** at the registrar's DNS panel:

   | Type | Name | Value |
   |---|---|---|
   | A | `@` | `185.199.108.153` |
   | A | `@` | `185.199.109.153` |
   | A | `@` | `185.199.110.153` |
   | A | `@` | `185.199.111.153` |
   | CNAME | `www` | `ahmedelius.github.io` |

3. **GitHub → repo → Settings → Pages**: confirm the custom domain is `elius.wiki`, then tick **Enforce HTTPS**.
4. Wait for DNS propagation (usually minutes, up to a few hours).

## Verify

```sh
getent hosts elius.wiki
curl -s "https://dns.google/resolve?name=elius.wiki&type=A"
curl -sI https://elius.wiki/
```

A successful setup returns GitHub's IPs for the A record and an `HTTP/2 200` from the site.
