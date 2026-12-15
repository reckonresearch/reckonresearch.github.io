# Reckon Research website

The public site at [reckonresearch.com](https://reckonresearch.com/) is a source-controlled collection of static HTML, CSS, and SVG files. There is no framework, package install, or production build step. GitHub Pages publishes the repository directly from `main`.

The home page is pre-rendered. Every measured cost, throughput, chart point, and explanatory sentence is in the initial HTML response. A crawler with JavaScript disabled can read the complete placement record. The home page has one small inline script for copying the install command; the Placement Index has no JavaScript.

## Pages

| Path | Purpose |
| --- | --- |
| `/` | Public measured record, placement chart, product entry points, method, FAQ |
| `/index/` | Static Placement Index: five like-for-like measured cells, ranked by cost per million served tokens |
| `/infrastructure/` | berth, sounding, and pilot |
| `/research/` | Research agenda and writing |
| `/audit/` | Audit notes |
| `/validation/` | berth hardware validation |
| `/writing/` | Essays and technical notes |
| `/about/`, `/contact/` | Company background and contact |
| `/berth/` | Compatibility redirect to `/infrastructure/` |

The home and index share a navy, blue, green, and amber visual system. Blue marks actions and links, green marks device-captured data and best value, and amber is reserved for the measured gap. Source tags use words as well as color.

## Content and sources

All measured values come from [reckonresearch/reckon](https://github.com/reckonresearch/reckon). The home and index figures are pinned to commit `167bfa50806c8043ce4dec767c1960029b2cca2a`.

The five home and index rows are p95 measurements for the same bf16 llama3-8b voice-agent workload: 512 prompt tokens, 128 output tokens, a 300 ms first-token target, and a 50 ms per-output-token target. Only like-for-like measured cells appear in the ranked set. The corpus contains seven measured cells and 420 traces in total; the pinned corpus was consolidated on November 8, 2026.

Useful source fields and files:

- `data/measured/README.md` and `data/measured/manifest.json` in the reckon repository.
- The per-cell JSONL files linked from each provenance tag on the site.
- `docs/bench.md` in the reckon repository for measurement and corpus method.
- [Chip Arena](https://arena.reckonresearch.com/) for the separate chip comparison product.

Do not change a measured figure by hand. Update the source corpus and regenerate or review the displayed record against it. Keep the displayed workload and targets identical when comparing rows. The 3.5x gap is derived from the cheapest and most expensive cells in the like-for-like set; the underlying cost ratio is approximately 3.5395.

## Files

```text
.
├── index.html                 Pre-rendered home page
├── index/index.html           Static Placement Index
├── assets/
│   ├── fonts/                 Self-hosted WOFF2 files and their licenses
│   ├── og-image.jpg           Social preview, 1200 by 630
│   ├── og-image.png           Original-resolution social preview
│   ├── reckon-mark-36.png     Small header and footer mark
│   └── reckon-mark-navy-512.png  Logo referenced by JSON-LD
├── css/, js/                  Styles and scripts for legacy pages
├── audit/, berth/, ...        Existing public routes
├── 404.html
├── robots.txt
├── sitemap.xml
└── CNAME                     reckonresearch.com
```

The new home and index use their own inline CSS. They do not load Google Fonts or any third-party scripts. Source Serif 4 is used for display headings, Inter for prose and interface text, and JetBrains Mono for figures, units, and commands. Font files and license notices are in `assets/fonts/`.

## Local preview

Use a local HTTP server so absolute asset paths and directory routes resolve correctly. Opening `index.html` directly with a `file://` URL is not the supported preview method.

```bash
python3 -m http.server 8080 --bind 127.0.0.1 --directory .
# Home: http://127.0.0.1:8080/
# Index: http://127.0.0.1:8080/index/
```

After editing content, check both pages at 1440 by 900, 390 by 844, and 320 px. Test with JavaScript disabled and with a keyboard. Inspect the source links, social metadata, robots file, sitemap, and direct routes. A browser preview does not verify the public domain.

## Publish

1. Create a focused branch from the latest `main`.
2. Commit the changed static files with a conventional commit message.
3. Open a pull request and review the diff and any configured checks.
4. Merge the pull request into `main`.
5. Confirm the GitHub Pages build for the merged commit, then request the public URLs.

The repository uses **GitHub Pages with legacy branch publishing**, not GitHub Actions. There is no deployment workflow to run. The published source is `main` at the repository root, the custom apex domain is `reckonresearch.com`, and HTTPS is enforced.

Publishing a commit does not guarantee that a browser, search index, or AI assistant has refreshed its copy. Check the public raw response after the Pages build finishes. Search indexing and assistant quotations are separate from crawlability.

## Metadata

The home page includes a canonical URL, Open Graph and Twitter Card metadata, and JSON-LD for `Organization`, `SoftwareSourceCode`, and a placement `Dataset`. The index includes `Organization` and its own placement `Dataset`. `robots.txt` allows crawling and points to the absolute sitemap. The sitemap lists public canonical pages, not redirects or private work.

The CNAME is the apex domain:

```text
reckonresearch.com
```

## Fonts and license

Source Serif 4, Inter, and JetBrains Mono are distributed under the SIL Open Font License 1.1. See `assets/fonts/LICENSES.md` for the font entries and upstream license links.

The repository's existing MIT license statement applies to the site code. Font licenses remain with their respective font projects. Public copy and third-party product names are not grants of vendor affiliation.
