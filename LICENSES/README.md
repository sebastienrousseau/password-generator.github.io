# Third-party licences

`_layouts/` is the `password-generator` theme for
[ssg-themes.github.io](https://github.com/sebastienrousseau/ssg-themes.github.io),
adapted from that repository's `jspassgen-site` theme at commit `cee0f05`,
which descends from the **Prism** theme (MIT, see `PRISM-THEME-MIT.txt`)
by way of the corrallib.github.io and kyberlib.github.io adaptations.
`page.html`, `main.js`, `skeletonic.min.css` and `theme-init.js` are
`jspassgen-site`'s; `styles.css` is `jspassgen-site`'s with this site's
blue colour tokens, a language menu and a logo hero; `base.html`,
`header.html`, `footer.html`, `index.html` and `404.html` are written for
this site from the same markup and classes, with every label read from
the page's front matter so one set of layouts serves four languages.
`scripts/contrast.py` and `scripts/anchor_headings.py` are adapted from
the same repository (MIT); the other scripts come from
jspassgen.github.io.
