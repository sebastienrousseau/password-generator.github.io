<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to password-generator.pro are documented here.

## [0.0.2] - Unreleased

### Changed

- The Cloudflare Workers say what they are: `password-generator` is now `password-generator-site` and
  `password-generator-preview` is now `password-generator-site-preview`. The route and the site are
  unchanged.
- The layouts come from the renamed, brand-free `passkey` theme
  (formerly `password-generator`) in ssg-themes.github.io. The product
  copy the old layouts printed now lives in each page's front matter,
  so the pages render as before.
- The site is built with ssg 0.0.77 instead of VuePress 1. ssg is
  pinned in `mise.toml` and installed in CI from its release archive,
  checked against the published SHA-256. The Node.js toolchain
  (`package.json`, `pnpm-workspace.yaml`, ESLint and Prettier
  configuration) is removed, and with it the 136 advisories `npm audit`
  reported against its dependency tree (6 critical, 37 high).
- The layouts are a declared ssg theme, `password-generator`, kept in
  ssg-themes.github.io; `make theme-sync` copies it and CI fails when
  `_layouts/` differs from the pinned commit.
- The pages are the same eight URLs in four languages (English at the
  root, `/de/`, `/es/`, `/fr/`), rewritten from the VuePress copy: the
  translations are corrected, the keywords no longer describe a dotfiles
  project, and the licence reads Apache-2.0 or MIT, as the app's
  repository says. Every page carries hreflang alternates, and the one
  `sitemap.xml` lists every page with its alternates.
- password-generator.pro is served from Cloudflare Workers static
  assets (WEBSITE-STANDARD section 1): `wrangler.jsonc` deploys `public/`
  as `password-generator-preview` on workers.dev from `feat/**` pushes
  and as `password-generator` on the `password-generator.pro/*` route
  from `main` (`deploy-cloudflare.yml`, a dry run on pull requests). A
  missing path answers with the site's 404 page and status 404, `/404`
  included (`worker/notFound.js`).
- GitHub Pages no longer deploys: `pages.yml` and `release.yml` (which
  pushed the build to `gh-pages`) are removed. The last Pages deployment
  stays as the fallback until password-generator.pro is verified on the
  Worker; the Pages site and the `gh-pages` branch are then deleted.
- Every image (logo, favicon, Open Graph card) comes from cloudcdn.pro;
  the pages' CSP allows that host for images.
- `/service-worker.js` now retires the VuePress PWA worker: a returning
  visitor's browser deletes the old caches and unregisters it, instead
  of showing the cached old site.
- `security.txt` (RFC 9116) is published at `/.well-known/security.txt`
  and `/security.txt`; `robots.txt` names the sitemap.
- Pinned GitHub Actions are kept current by Dependabot, with a 7-day
  cooldown.

### Added

- `docs/WEBSITE-RUNBOOK.md`, the site's checklist against the website
  standard.
