<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Password Generator Pro Website Runbook

Domain: password-generator.pro · Repository: sebastienrousseau/password-generator.github.io · Worker: password-generator
Last verified: 2026-12-08

Part 2 of `WEBSITE-STANDARD.md`, filled in for this site. Output
directory: `public`. Security contact:
`https://github.com/sebastienrousseau/password-generator.github.io/security/advisories/new`.
Policy:
<https://github.com/sebastienrousseau/password-generator.github.io/security/policy>.
Retired paths: `/docs` (the desktop app's "Documentation" link) to
`/about/`, a zone rule. docs.password-generator.pro has no documentation
to serve: it 301s to `/about/`, a zone rule (today it answers 525, see
the log).

## 1. Hosting and deploy
- [x] Workers named by product and type
  (2026-12-29: `password-generator` is now `password-generator-site` and `password-generator-preview` is now
  `password-generator-site-preview`; earlier entries use the old names.)
- [x] wrangler config: preview and env.production, route password-generator.pro/*
  (`wrangler.jsonc`: `password-generator-preview` on workers.dev,
  `env.production` `password-generator` with route
  `password-generator.pro/*`, zone_name `password-generator.pro`;
  2026-12-08 `npx wrangler@4.168.0 deploy --dry-run` passes for both
  environments).
- [x] not_found_handling 404-page; html_handling auto-trailing-slash
  (`wrangler.jsonc`; `worker/notFound.js` answers `/404` and `/404/`
  with status 404; 2026-12-08 on the preview `/no-such-page`, `/404`
  and `/404/` answer 404, `/about` and `/about/index.html` 307 to
  `/about/`).
- [x] Deploy workflow: preview on pull requests, production from main
  (`.github/workflows/deploy-cloudflare.yml`: dry run on pull requests,
  preview on `feat/**` pushes, production on `main`).
- [x] Deploy token created by the owner and stored as a secret
  (2026-12-08: the `feat/v0.0.2` push deployed `password-generator-preview`
  with CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID, run 48058176200
  success; values never read. `gh secret list` could not run: gh was
  unavailable).
- [ ] GitHub Pages kept as fallback until one release has shipped.
  0.0.2 removes `pages.yml` and `release.yml`, so main deploys only the
  Worker; the last Pages deployment stays as the fallback until the live
  domain is verified on the Worker, then the Pages site and `gh-pages`
  are deleted (`/tmp/password-generator.github.io/finish-release.sh`).
  Pending.

## 2. Cloudflare zone
- [ ] DNSSEC on, DS at registrar, AD returned. 2026-12-08
  `dig +dnssec password-generator.pro @1.1.1.1`: no `ad` flag.
  Pending: owner zone script (step D).
- [x] Apex and www proxied; verification records DNS-only (2026-12-08:
  apex and www resolve to Cloudflare 104.21.59.6 and 172.67.167.97; the
  two `google-site-verification` TXT records are DNS-only by nature).
- [x] SPF -all, DMARC reject, null MX, empty DKIM (2026-12-08 `dig`:
  `v=spf1 -all`; `_dmarc` `p=reject; sp=reject`; MX `0 .`;
  `*._domainkey` `v=DKIM1; p=`).
- [x] CAA (2026-12-08 `dig CAA`: digicert.com, letsencrypt.org,
  pki.goog, ssl.com and comodoca.com, issue and issuewild).
- [ ] Full (strict), TLS >= 1.2, TLS 1.3, Always HTTPS, HTTPS rewrites.
  Always HTTPS is on (`http://password-generator.pro/` 301 to
  `https://`). The mode is Full, not strict: the apex origin (GitHub
  Pages) presents only `*.github.io` and is accepted. Pending: owner
  zone script (step E, after Pages is retired).
- [ ] HSTS 12 months, includeSubDomains, preload; preload list submitted.
  The zone sends `max-age=31536000; includeSubDomains; preload` (seen on
  docs.password-generator.pro); preload submission not verified.
  Pending: owner.
- [ ] Redirect 1: retired paths (`/docs` to `/about/`), ordered first.
  2026-12-08 `/docs` answers 404. Pending: owner zone script (step A).
- [ ] Redirect 2: www to apex, one hop, both schemes. 2026-12-08
  `http://www.password-generator.pro/about/?q=1` takes two hops
  (to `https://www`, then the apex). Pending: owner zone script (step A).
- [ ] Redirect 3: /index.html to directory. 2026-12-08
  `/about/index.html` answers 200 from GitHub Pages; the Worker answers
  307. Pending: owner zone script (step A).
- [ ] Redirect 4: trailing slash. 2026-12-08 `/about` answers 301 from
  GitHub Pages; the Worker answers 307. Pending: owner zone script
  (step A).
- [ ] Security headers rule, CSP covering every third-party host.
  Every page carries a CSP meta tag (images from cloudcdn.pro only) and
  the deployed `_headers` sets CSP, `X-Content-Type-Options`,
  `Referrer-Policy` and `Permissions-Policy` (seen on the preview); the
  zone rule is not verified. Pending: owner zone script.
- [ ] Cache rule for fingerprinted assets. Pending: owner zone script.
- [ ] WAF managed rules and the scanner/method block rule. Pending:
  owner zone script.
- [ ] Rate limit, log read after one week. Pending: owner zone script.
- [ ] Bot Fight Mode off, no AI-crawler block, Email Obfuscation off.
  Pending: owner zone script.
- [ ] security.txt: Contact (GitHub advisories), Policy, Expires
  2027-11-30. The site publishes it at both paths (preview: 200 for
  `/.well-known/security.txt` and `/security.txt`). On the live domain
  Cloudflare's managed security.txt shadows it with a personal mailbox.
  Pending: owner zone script (step C).

## 3. Build
- [x] ssg at the latest release, pinned in mise (`mise.toml`
  `"cargo:ssg" = "0.0.77"`; CI installs the 0.0.77 musl archive checked
  against SHA-256 `4e2633b0...5a55452`, the digest the release API
  reports, 2026-12-08).
- [x] Post-build script idempotent; drops unpublished outputs (2026-12-08:
  running `post-build.py` and `prune-output.py` a second time over a
  built tree leaves it byte-identical, `diff -rq` empty; the nested
  per-directory copies, the news and per-locale sitemaps, ssg caches,
  `CNAME` and `/404/` are removed).
- [x] No development host in the output (`check-seo.py`: 0 problems).

## 4. Pages and SEO
- [x] Canonical, og:url, hreflang, sitemap and links use /x/
  (`check-seo.py`: 0 problems; hreflang alternates rewritten from
  `/x/index.html` to `/x/`).
- [x] Titles <= 60, descriptions 110 to 160, unique (titles 39 to 60,
  descriptions 140 to 159 characters, all different).
- [x] One h1 per page (the hero headline; content headings start at h2).
- [x] noindex on 404, thank-you and retired pages; not in the sitemap
  (`404.html` carries `noindex, follow`; the sitemap lists the eight
  content pages only).
- [x] JSON-LD valid (`ssg audit`: `[jsonld] OK`).
- [x] llms.txt (lists the eight pages by canonical URL).
- [x] Every external link 200; forms post to real endpoints (2026-12-08
  every GitHub, semver.org, sebastienrousseau.com,
  static-site-generator.com and skeletonic.com link answered 200; the
  site has no form).
- [ ] Image alt, width and height; social cards. Every image has alt,
  width and height (`ssg audit` `[images] OK`). The social card
  `https://cloudcdn.pro/password-generator-pro/v1/og/home.png` is not
  on cloudcdn.pro yet. Pending: upload.

## 5. Search consoles
- [ ] Google Search Console verified; sitemap submitted; old ones removed.
  Two `google-site-verification` TXT records exist. Pending: owner.
- [ ] Bing Webmaster Tools verified; sitemap submitted. `BingSiteAuth.xml`
  is published. Pending: owner.
- [ ] Ahrefs Webmaster Tools verified; site audit run. Pending: owner.
- [ ] Fixed issues sent for validation after the release. Pending: owner.

## 6. Release
- [ ] feat/v0.0.2 pull request, preview checked, merged by the owner.
  Preview checked 2026-12-08 (every page 200, 404 page 404, pages
  byte-identical to `public/`). PR and merge pending:
  `/tmp/password-generator.github.io/finish-release.sh`.

## 7. Verification (live domain, after deploy)
- [ ] Every check in WEBSITE-STANDARD.md section 7 passes. Pending:
  production deploy and the zone script.

## Log
- 2026-12-08: VuePress 1 site ported to ssg 0.0.77 with the
  `password-generator` theme, four locales; `make build` passes (contrast
  297 pairs, quality gate 10/10, `ssg audit` all gates, `check-seo` 0).
  `npm audit` on the removed VuePress tree: 136 advisories (6 critical,
  37 high), gone with it.
- 2026-12-08: `feat/v0.0.2` pushed; Deploy Cloudflare run 48058176200
  success; preview
  `password-generator-preview.team-rousseau-account.workers.dev` serves
  all eight pages 200 and `/no-such-page` 404.
- 2026-12-08: docs.password-generator.pro answers HTTPS with 525
  (`curl -q -sI`); `dig` shows it proxied by Cloudflare; HTTP 301s to
  HTTPS, then Cloudflare fails the TLS handshake with the record's origin.
  The zone script prints the record, points the host at the
  `/about/` redirect with proxied dummy records, and removes the origin.
