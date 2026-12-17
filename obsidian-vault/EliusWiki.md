---
title: EliusWiki — EliusWiki
slug: /wiki/eliuswiki.html
description: EliusWiki is a personal encyclopedia about Elius. Purpose, design, technical notes, and contributing.
aliases: [About EliusWiki]
tags: [about, website]
---

# EliusWiki

*From EliusWiki, the personal encyclopedia*  
Last edited 21 November 2026 · 4 min read · 1 contributor

> [!quote] Lead
> EliusWiki is a personal encyclopedia about [[Elius]]. It is built as a static website with plain HTML, CSS, and JavaScript, and is designed to be fast, readable, and easy to maintain.

> [!note] Quick facts
> - **Type:** Personal encyclopedia
> - **Owner:** [[Elius]]
> - **Domain:** elius.eu.org
> - **Launched:** 21 November 2026
> - **Stack:** HTML, CSS, JavaScript
> - **Status:** Active

## Purpose

Most personal information online is scattered across profiles, captions, and messages. EliusWiki gives that information a stable address and a structure: a lead section, a few clear headings, and references for the facts that can be checked.

The wiki is not intended to be a complete biography. It is a public notebook with encyclopedia manners — small enough to read in one sitting, structured enough to grow.

## Design

The visual language is paper and ink: a warm neutral background, a serif for headings, a sans-serif for body text, and a single cobalt blue for links. A vermilion accent marks the details that matter — the logo dot, the active tab, and the open sections.

The layout follows a familiar wiki pattern: a persistent sidebar, an article header with tabs, a table of contents, an infobox, and references. It is responsive, supports a dark theme, and keeps the reading column narrow enough to be comfortable.

## Technical notes

The site is entirely static. There is no build step, no framework, and no database. The pages are hand-written HTML; `assets/css/wiki.css` holds the design system; `assets/js/wiki.js` adds search, theme switching, the mobile menu, and table-of-contents highlighting.

Search is client-side. The index lives in `assets/js/search-index.js` and is small enough to load with the page. The site can be hosted on GitHub Pages, Cloudflare Pages, Netlify, Vercel, or any static file server.

## Contributing

Corrections, additions, and project entries are welcome by email. Send a short note with the page you are correcting and, where possible, a link that supports the change.

> [!tip] How to submit a change
> Email [ahmedelius34@hotmail.com](mailto:ahmedelius34@hotmail.com?subject=EliusWiki%20edit) with the subject “EliusWiki edit”. Include the page name, the exact change, and a source if one exists.

## Recent changes

- **21 November 2026:** EliusWiki created with the home page, the Elius article, this article, a projects page, a contact page, and an article index.
- **21 November 2026:** Added client-side search, dark mode, print styles, and a responsive sidebar.
- **21 November 2026:** Set the intended canonical domain to **elius.eu.org**.

## Domain and hosting

The intended canonical domain is **elius.eu.org**. At the time of the build, a public RDAP lookup returned no registration record for the name, which suggests it may be available; availability should be confirmed with a registrar before purchase. See [[Domain & Hosting]] for the current status and setup steps.

The project includes a `CNAME` file for GitHub Pages and is ready for any static host. Once the domain is registered, point it at the host and enable HTTPS. The canonical URLs, sitemap, and Open Graph metadata already use `https://elius.eu.org`.

## References

1. EliusWiki project files, including `index.html`, `assets/css/wiki.css`, and `assets/js/wiki.js` (21 November 2026).
2. Public contact email: [ahmedelius34@hotmail.com](mailto:ahmedelius34@hotmail.com).

---

**Categories:** #personal-wikis #websites · See [[All articles]]
