<!-- markframe:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/hero.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/hero-light.svg"/><img src="./brand/readme/hero.svg" width="100%" alt="oakfall.app -- Moss paper &amp; ink. The public face of Oakfall."/></picture>
</p>

<p align="center">
  <a href="https://oakfall.app/"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-oakfall-app.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-oakfall-app-light.svg"/><img src="./brand/readme/nav-oakfall-app.svg" alt="oakfall.app"/></picture></a>&nbsp;
  <a href="https://oakfall.app/preview"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-live-preview.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-live-preview-light.svg"/><img src="./brand/readme/nav-live-preview.svg" alt="Live Preview"/></picture></a>&nbsp;
  <a href="brand/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-brand-guide.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-brand-guide-light.svg"/><img src="./brand/readme/nav-brand-guide.svg" alt="Brand Guide"/></picture></a>&nbsp;
  <a href="#updating-the-site"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/nav-updating.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/nav-updating-light.svg"/><img src="./brand/readme/nav-updating.svg" alt="Updating"/></picture></a>
</p>

<p align="center">
  <a href="#updating-the-site"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-static-pages-assets.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-static-pages-assets-light.svg"/><img src="./brand/readme/card-static-pages-assets.svg" width="48.8%" alt="Static Pages &amp; Assets"/></picture></a>&nbsp;
  <a href="brand/README.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/card-oakfall-brand-kit.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/card-oakfall-brand-kit-light.svg"/><img src="./brand/readme/card-oakfall-brand-kit.svg" width="48.8%" alt="Oakfall Brand Kit"/></picture></a>
</p>

---
<!-- markframe:end -->

# oakfall-site

The public face of [Oakfall](https://github.com/oakfall/oakfall): the website, the brand, and shared resources.

<!-- markframe:block:site-pipeline:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/diagram-site-pipeline.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/diagram-site-pipeline-light.svg"/><img src="./brand/readme/diagram-site-pipeline.svg" width="100%" alt="STATIC SITE BUILD &amp; PUBLISH FLOW -- BUILD-SITE.PY → MOSS ASSETS → STATIC HTML → GITHUB PAGES"/></picture>
</p>
<!-- markframe:block:site-pipeline:end -->

<!-- markframe:block:site-pages-table:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/table-site-pages-table.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/table-site-pages-table-light.svg"/><img src="./brand/readme/table-site-pages-table.svg" width="100%" alt="TABLE 1 — REPOSITORY SURFACE · SOURCE VS GENERATED ARTIFACTS"/></picture>
</p>
<!-- markframe:block:site-pages-table:end -->

- The pages (`index.html`, `features.html`, `gall.html`, `pricing.html`, `download.html`, `faq.html`) are **generated** by `hack/build-site.py` and served by GitHub Pages at https://oakfall.app/
- `assets/site.css` and `assets/site.js`: the shared styles and behaviour (theme toggle, the typed banner, Gall in the word, Gall the scroll guide, the arrow-key easter egg).
- `assets/shots/`: screenshots of the app's desk used on the pages.
- `preview/index.html`: the in-browser desk at https://oakfall.app/preview, copied from the app's preview build.
- `brand/`: logo files, colours, type, and voice. Start with [brand/README.md](brand/README.md).
- `CNAME`: the custom domain for GitHub Pages. Do not delete it, or oakfall.app stops serving.

## Updating the site

<!-- markframe:block:site-build-cli:start -->
<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/code-site-build-cli.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/code-site-build-cli-light.svg"/><img src="./brand/readme/code-site-build-cli.svg" width="100%" alt="SESSION 1 — REGENERATE STATIC PAGES AND PREVIEW OVER LOCAL HTTP"/></picture>
</p>

<details>
<summary>Copy runnable commands</summary>

```bash
python3 hack/build-site.py
python3 -m http.server 8000
```

</details>
<!-- markframe:block:site-build-cli:end -->

1. Edit the page content in `hack/build-site.py` (one shell for the header, tabs and footer, then one block per page) or the shared files in `assets/`. Do not hand-edit the generated `.html` pages; the next build overwrites them.
2. Build: `python3 hack/build-site.py`.
3. Look at it: open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
4. Commit with `git commit -s` and push to `main`. GitHub Pages rebuilds on push, usually within a minute; https://oakfall.app may serve the old copy from cache for another few seconds.

The FAQ's questions live in `hack/faq-body.html` between the `faq:start` and `faq:end` markers, which the importer's FAQ sync replaces. The social card is `brand/social/social-preview.html`, rendered to `social-preview.png` at 1280×640 with any headless browser.

<!-- markframe:block:site-brand-callout:start -->
<p align="center">
  <a href="brand/README.md">
    <picture><source media="(prefers-color-scheme: dark)" srcset="./brand/readme/callout-site-brand-callout.svg"/><source media="(prefers-color-scheme: light)" srcset="./brand/readme/callout-site-brand-callout-light.svg"/><img src="./brand/readme/callout-site-brand-callout.svg" width="100%" alt="MOSS BRAND RULES: Green-tinted paper, deep moss action, light by default — no orange-and-black"/></picture>
  </a>
</p>
<!-- markframe:block:site-brand-callout:end -->

Brand rules that the pages follow: the wordmark is Plus Jakarta Sans 700 with Gall as the l, in every layout; the look is Moss (green-tinted paper, deep moss for action), light by default, with a forest-green dark mode on the toggle; no orange-and-black.

The plugin and spec live in [oakfall](https://github.com/oakfall/oakfall). The importer lives in [scrivener-to-obsidian](https://github.com/oakfall/scrivener-to-obsidian).

Oakfall is independent. Product names belong to their owners.

Text and design: Apache License 2.0, copyright 0xSpectra LLC and the Oakfall Authors. Logo files: trademarks of 0xSpectra LLC; use them to refer to Oakfall, never to imply endorsement. See TRADEMARKS.md in the oakfall repository.
