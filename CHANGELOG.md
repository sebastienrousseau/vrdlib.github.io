<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to vrdlib.com are documented here.

## [0.0.3] - Unreleased

### Removed

- The `/documentation/` page. A zone rule 301s that path to
  docs.vrdlib.com, so the sitemap listed a redirect and the live
  sitemap check failed. The theme's header and footer links and the
  getting-started link now point at
  `https://docs.vrdlib.com/vrd/index.html` directly.

### Changed

- The Cloudflare Workers say what they are: `vrdlib` is now `vrdlib-site` and
  `vrdlib-preview` is now `vrdlib-site-preview`. The route and the site are
  unchanged.

## [0.0.2] - 2026-12-08

### Added

- The site is served from Cloudflare Workers static assets
  (`wrangler.jsonc`): `deploy-cloudflare.yml` deploys the
  `vrdlib-preview` Worker on workers.dev from `feat/**` pushes and the
  `vrdlib` Worker on the `vrdlib.com/*` route from `main`, after a dry
  run on pull requests. A missing path returns the root `404.html` with
  status 404, `/404` included (`worker/notFound.js`).
- `scripts/prune-output.py` removes what the host must not serve: the
  per-directory sitemap, feed, robots and manifest copies, the news
  sitemap, `CNAME`, ssg's build caches and `/404/`. It publishes the
  RFC 9116 `security.txt` at the root as well as in `.well-known/`
  (ssg wrote an empty root file).
- `mise.toml` pins ssg 0.0.77, the release CI installs.
- Dependabot keeps the pinned GitHub Actions up to date.
- `docs/WEBSITE-RUNBOOK.md`: `WEBSITE-STANDARD.md` part 2 for this
  site, each line ticked with what was run and what it returned.

- `scripts/check-seo.py` runs in `make build` and fails on the URL
  defects Ahrefs Site Audit reports: internal links to `index.html` or
  `.html`, sitemap entries that are not a page's canonical URL, hreflang
  and `og:url` values that differ from the canonical, and published URLs
  on a development host.
- `make theme-sync`, and a "Layouts match the theme" job in the quality
  gate that fails when `_layouts/` differs from `themes/vrdlib` in
  ssg-themes.github.io at the pinned commit.

### Changed

- The layouts come from the renamed, brand-free `entropy` theme
  (formerly `vrdlib`) in ssg-themes.github.io. The product copy the
  old layouts printed now lives in each page's front matter, so the
  pages render as before.
- `main` deploys only the Worker: the GitHub Pages workflow is removed.
  The last Pages deployment stays as the fallback until vrdlib.com is
  verified on the Worker, and the Pages site is then deleted.
- The build writes `public/` instead of `docs/`, which now holds
  `docs/WEBSITE-RUNBOOK.md`.
- The logo and favicon come from cloudcdn.pro. `ai-plugin.json` and
  `mcp.json` are no longer published: they named endpoints the site
  does not have.
- The build scripts pass ruff 0.17.6, and no function is over the
  complexity ceilings (cyclomatic 10, cognitive 15, 60 lines).
- The privacy and "Made with SSG" pages name Cloudflare as the host.
- `security.txt` expires on 30 November 2027, under a year ahead.
- The accessibility and terms page descriptions are 110 characters or
  more, the lower bound of WEBSITE-STANDARD section 4.

- Rebuilt the site with Static Site Generator 0.0.77, the latest
  release, replacing the 2024 Shokunin site. The layouts come from the
  `vrdlib` site theme in ssg-themes.github.io, built on Prism and
  coloured from the vrd logo. With them the site takes the gallery's
  44px round mode control, masthead links at least 44px wide (WCAG
  2.5.5), a Display P3 block for the accent and focus colours, and a
  code comment colour that follows the mode toggle.
- Rewrote every page from the vrd repository and the 0.0.15 release on
  crates.io (1 December 2026): the site describes the Xoshiro256++
  default, the optional PCG, ChaCha20, SIMD and quasi-random backends
  and the Rust 1.89 minimum, instead of the Mersenne Twister-only 0.0.6
  API, and no longer suggests the default generator for cryptography.
- Every page title is 30 to 60 characters and every description 70 to
  160, the ranges Ahrefs checks; fourteen pages were outside them.
- `make build` checks colour contrast (WCAG AAA), requires ssg's quality
  gate at 10/10, verifies every `#fragment` and SRI hash, renders one
  social image per page, checks URLs and runs `ssg audit`; the Pages
  workflow builds and deploys the result instead of uploading committed
  output.
- Removed Google Analytics, reCAPTCHA and the third-party scripts the old
  pages loaded; the site sets no cookies.

### Fixed

- `SECURITY.md` and the security page sent reporters to "the email
  address in vrd's security policy", which now names only GitHub
  private vulnerability reporting; both point there.
- `reuse lint` failed: `LICENSES/` held a README and a renamed MIT
  text instead of SPDX licence texts, and 37 files lacked copyright or
  licensing data. `LICENSES/` now holds `Apache-2.0.txt` and `MIT.txt`,
  `REUSE.toml` covers the files that cannot carry a header (the Prism
  theme files as MIT), and the Prism notice moves to `THIRD-PARTY.md`.
  A `licensing` job in `quality-gate.yml` runs `reuse lint` (reuse
  6.3.0) on every pull request so it stays compliant.

## [0.0.1] - 2026-10-26 (merged, not tagged)

### Changed

- Licensed the site's source under Apache-2.0 OR MIT.
- Deployed GitHub Pages with GitHub Actions instead of from a branch.
