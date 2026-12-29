<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# vrdlib.com Website Runbook

Domain: vrdlib.com · Repository: sebastienrousseau/vrdlib.github.io · Worker: vrdlib
Last verified: 2026-12-08

Part 2 of `WEBSITE-STANDARD.md`, filled in for this site. Output
directory: `public`. Security contact:
`https://github.com/sebastienrousseau/vrd/security/advisories/new`.
Policy: <https://github.com/sebastienrousseau/vrd/security/policy>.
Retired paths: `/documentation` (and everything under it) to
<https://docs.vrdlib.com/vrd/index.html>, a zone rule. The library's
documentation lives at docs.vrdlib.com (from the vrd repository);
doc.vrdlib.com only 301s there, keeping path and query (2026-12-08:
`http://doc.vrdlib.com/x/?q=1` answers 301 to
`https://docs.vrdlib.com/x/?q=1`).

## 1. Hosting and deploy
- [x] Workers named by product and type
  (2026-12-29: `vrdlib` is now `vrdlib-site` and `vrdlib-preview` is now
  `vrdlib-site-preview`; earlier entries use the old names.)
- [x] wrangler config: preview and env.production, route vrdlib.com/*
  (`wrangler.jsonc`: `vrdlib-preview` on workers.dev, `env.production`
  `vrdlib` with route `vrdlib.com/*`, zone_name `vrdlib.com`;
  2026-12-08 `npx wrangler@4.168.0 deploy --dry-run` passes for both).
- [x] not_found_handling 404-page; html_handling auto-trailing-slash
  (`wrangler.jsonc`; `worker/notFound.js` answers `/404` and `/404/`
  with status 404).
- [x] Deploy workflow: preview on pull requests, production from main
  (`.github/workflows/deploy-cloudflare.yml`: dry run on pull requests,
  preview on `feat/**` pushes, production on `main`; 2026-12-08 the
  `feat/v0.0.2` push at 2b35c07 deployed the preview: `deploy` success).
- [x] Deploy token created by the owner and stored as a secret
  (CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID; values never read.
  `gh secret list` could not run on 2026-12-08, as gh was unavailable;
  the preview deploy at 2b35c07 succeeded with them).
- [ ] GitHub Pages kept as fallback until one release has shipped.
  The Pages workflow is removed in 0.0.2, so main deploys only the
  Worker; the last Pages deployment stays configured as the fallback
  until the live domain is verified on the Worker, then the Pages site
  is deleted (`gh api -X DELETE repos/sebastienrousseau/vrdlib.github.io/pages`).
  Pending.

## 2. Cloudflare zone
- [ ] DNSSEC on, DS at registrar, AD returned. Pending: owner zone script
  (2026-12-08 `dig +dnssec vrdlib.com @1.1.1.1`: no `ad` flag).
- [ ] Apex and www proxied; verification records DNS-only. Pending: owner
  zone script (apex and www resolve to Cloudflare addresses; the record
  types and proxy flags need the API).
- [x] SPF -all, DMARC reject, null MX, empty DKIM (2026-12-08 `dig`:
  `v=spf1 -all`; `_dmarc` `p=reject; sp=reject`; MX `0 .`;
  `*._domainkey` `v=DKIM1; p=`).
- [x] CAA (2026-12-08 `dig CAA vrdlib.com`: letsencrypt.org, pki.goog,
  ssl.com, digicert.com, comodoca.com, issue and issuewild).
- [ ] Full (strict), TLS >= 1.2, TLS 1.3, Always HTTPS, HTTPS rewrites.
  Pending: owner zone script (`http://vrdlib.com/` answers 301 to
  https; the other settings need the API).
- [ ] HSTS 12 months, includeSubDomains, preload; preload list submitted.
  Pending: owner zone script (2026-12-08 the apex sends
  `max-age=31536000; includeSubDomains; preload`; preload list
  submission not checked).
- [x] Redirect 1: retired paths (/documentation), ordered first
  (2026-12-08 `https://vrdlib.com/documentation/` answers 301 to
  `https://docs.vrdlib.com/vrd/index.html`).
- [ ] Redirect 2: www to apex, one hop, both schemes. Pending: owner zone
  script (2026-12-08 `https://www.vrdlib.com/about/?q=1` answers 301 to
  `https://vrdlib.com/`, dropping path and query; `http://www` takes
  two hops).
- [ ] Redirect 3: /index.html to directory. Pending: owner zone script
  (2026-12-08 `/about/index.html` answers 200 on GitHub Pages, 307 on
  the Worker).
- [ ] Redirect 4: trailing slash. Pending: owner zone script (the Worker
  answers 307; the zone rule makes it one 301).
- [ ] Security headers rule, CSP covering every third-party host. Pending:
  owner zone script (2026-12-08 the apex sends nosniff, Referrer-Policy,
  Permissions-Policy and X-Frame-Options; the CSP with per-page script
  hashes comes from ssg's `_headers`, which Workers static assets apply.
  The CSP meta in `themes/entropy` allows cloudcdn.pro images).
- [ ] Cache rule for fingerprinted assets. Pending: owner zone script.
- [ ] WAF managed rules and the scanner/method block rule. Pending: owner
  zone script.
- [ ] Rate limit, log read after one week. Pending: owner zone script.
- [ ] Bot Fight Mode off, no AI-crawler block, Email Obfuscation off.
  Pending: owner zone script.
- [ ] security.txt: Contact
  https://github.com/sebastienrousseau/vrd/security/advisories/new,
  Policy https://github.com/sebastienrousseau/vrd/security/policy,
  Expires 2027-11-30 (`.well-known/security.txt`, published at both
  paths by prune-output.py; 2026-12-08 the preview serves it at both).
  Pending: owner zone script. On vrdlib.com, Cloudflare's managed
  security.txt answers first (Contact mailto, Expires 2027-10-30, no
  Policy) and the root `/security.txt` is empty on GitHub Pages.

## 3. Build
- [x] ssg at the latest release, pinned in mise (2026-12-08 the
  static-site-generator latest release is v0.0.77; `mise.toml` pins
  `cargo:ssg` 0.0.77; CI checks the archive SHA-256 4e2633b0...5452,
  matched against the release asset's published digest and a download).
- [x] Post-build script idempotent; drops unpublished outputs
  (`scripts/prune-output.py`: a second run leaves the tree hash
  unchanged; drops nested sitemap/feed copies, news-sitemap.xml, CNAME,
  ssg build caches, `/404/`, the self-hosted logo; ai-plugin.json and
  mcp.json are off in `ssg.toml`).
- [x] No development host in the output (`scripts/check-seo.py` in
  `make build`: 0 problems; 2026-12-08 preview home page: none).

## 4. Pages and SEO
- [x] Canonical, og:url, hreflang, sitemap and links use /x/
  (`scripts/check-seo.py`: 0 problems, 2026-12-08).
- [x] Titles <= 60, descriptions 110 to 160, unique (2026-12-08 scan of
  16 built pages: titles 37 to 56, descriptions 123 to 154; terms and
  accessibility descriptions lengthened to 126 and 128 characters).
- [x] One h1 per page (same scan).
- [x] noindex on 404, thank-you and retired pages; not in the sitemap
  (404.html carries `noindex, follow`; sitemap lists 16 pages, no 404;
  the site has no thank-you page).
- [x] JSON-LD valid (`ssg audit` jsonld gate OK).
- [x] llms.txt (written by post-build.py from the sitemap entries;
  preview `/llms.txt` 200).
- [x] Every external link 200; forms post to real endpoints (2026-12-08:
  27 external links, all 200; the contact form posts to formspree.io).
- [ ] Image alt, width and height; social cards. Logo has alt, width
  and height; every page has a 1200x630 Open Graph card. Pending: the
  cards and `images/screenshot.png` are served from vrdlib.com, not
  cloudcdn.pro, until they are uploaded there.

## 5. Search consoles
- [ ] Google Search Console verified; sitemap submitted; old ones removed.
  Pending: owner (two google-site-verification TXT records exist).
- [ ] Bing Webmaster Tools verified; sitemap submitted. Pending: owner.
- [ ] Ahrefs Webmaster Tools verified; site audit run. Pending: owner.
- [ ] Fixed issues sent for validation after the release. Pending: owner.

## 6. Release
- [ ] feat/v<next> pull request, preview checked, merged by the owner.
  PR #5 (feat/v0.0.2). Preview checked 2026-12-08 on
  vrdlib-preview.team-rousseau-account.workers.dev at 2b35c07: `/` 200,
  `/no-such-page` 404 with the site's 404 page, `/404` and `/404/` 404,
  all 16 sitemap URLs 200, `/about` and `/about/index.html` 307 to
  `/about/`, `CNAME`, `/logo.svg`, `.ssg-plugin-cache.json`,
  `ai-plugin.json`, `mcp.json` and nested sitemaps 404, `security.txt`
  200 at both paths, no development host, logo from cloudcdn.pro, CSP
  from `_headers`. Pending: merge.

## 7. Verification (live domain, after deploy)
- [ ] Every check in WEBSITE-STANDARD.md section 7 passes. Pending.

## Log
- 2026-12-08: migration to Workers static assets prepared on
  feat/v0.0.2; zone checks above read with curl and dig.
