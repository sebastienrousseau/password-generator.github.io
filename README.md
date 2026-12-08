<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/password-generator-pro/v1/logos/password-generator-pro.svg" alt="Password Generator Pro logo" width="120" />
</p>

<h1 align="center">password-generator.pro</h1>

<p align="center">
  The source of <a href="https://password-generator.pro/">password-generator.pro</a>,
  the website of the Password Generator Pro desktop app, in English,
  German, Spanish and French.
</p>

---

## What this is

[Password Generator Pro](https://github.com/sebastienrousseau/password-generator-pro)
is a free, open-source desktop app for macOS, Linux and Windows that
creates strong, unique and random passwords on your device. This
repository builds its website: a home page and an about page in four
languages, served from Cloudflare Workers static assets.

## Build

Requirements: [mise](https://mise.jdx.dev/) (it installs the `ssg`
release pinned in `mise.toml`, currently 0.0.77) and Python 3.11 or
newer.

```bash
git clone https://github.com/sebastienrousseau/password-generator.github.io.git
cd password-generator.github.io
mise install
make build    # build into public/ and run every check
make serve    # build, then serve on http://127.0.0.1:8000
```

`make build` fails on any of these:

- `scripts/contrast.py`: a colour token pair below WCAG AAA (7:1 text,
  3:1 UI) in light or dark mode;
- ssg's 10-pillar quality gate, an SRI hash that does not match its file,
  or a dangling `#fragment` (`scripts/post-build.py`,
  `scripts/anchor_headings.py`);
- `ssg audit` (WCAG, JSON-LD, hreflang, CSP/SRI, links, metadata, feeds,
  images);
- `scripts/check-seo.py`: a non-canonical internal link, sitemap entry,
  `og:url` or hreflang alternate, or a development host in the output.

## Layout

| Path | What it holds |
| :--- | :--- |
| `_posts/` | The pages: English at the top level, `de/`, `es/` and `fr/` for the translations |
| `_layouts/` | The `password-generator` theme from [ssg-themes.github.io](https://github.com/sebastienrousseau/ssg-themes.github.io); change it there and run `make theme-sync THEME_DIR=<ssg-themes>/themes/password-generator` |
| `ssg.toml` | Site configuration, including the four locales |
| `scripts/` | Post-build fixes and checks, run by `make build` |
| `static/` | Files copied as they are: `BingSiteAuth.xml`, and `service-worker.js`, which retires the service worker of the previous site |
| `.well-known/security.txt` | RFC 9116 contact, also published at `/security.txt` |
| `wrangler.jsonc`, `worker/` | Cloudflare Workers static assets; `worker/notFound.js` answers `/404` with status 404 |
| `docs/WEBSITE-RUNBOOK.md` | The site's checklist against the website standard, with evidence |

Every image on the site is served from
[cloudcdn.pro](https://cloudcdn.pro/); the pages' CSP allows that host for
images and nothing else outside the site.

## Deploy

`.github/workflows/deploy-cloudflare.yml` builds the site and deploys
`public/`:

- pull request: a `wrangler deploy --dry-run` of both Workers;
- push to a `feat/**` branch: the `password-generator-preview` Worker on
  workers.dev;
- push to `main`: the `password-generator` Worker on the
  `password-generator.pro/*` route.

`.github/workflows/quality-gate.yml` runs `make build` on every pull
request and checks that `_layouts/` matches the theme at its pinned
commit.

## License

Dual-licensed under the [Apache License 2.0](LICENSE-APACHE) or the
[MIT licence](LICENSE-MIT), at your option. `LICENSES/` lists the
third-party code the layouts and scripts are adapted from.

Unless you explicitly state otherwise, any contribution intentionally
submitted for inclusion in the work by you, as defined in the Apache-2.0
license, shall be dual licensed as above, without any additional terms or
conditions.
