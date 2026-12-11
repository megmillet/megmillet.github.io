# megmillet.github.io

Quarto source for <https://megmillet.github.io>.
Structure adapted from [fjhickernell.github.io](https://github.com/fjhickernell/fjhickernell.github.io).

## Edit locally

Install [Quarto](https://quarto.org/docs/get-started/), then:

```bash
quarto preview        # live preview; refreshes as you save
quarto render         # full build into _site/ (not committed)
```

## Where things live

| What | File |
|---|---|
| Site title, navbar, footer, theme | `_quarto.yml` |
| Home page (bio, links, photo) | `index.qmd` |
| Fonts, layout (both themes) | `site.scss` |
| Light / dark colours | `light.scss`, `dark.scss` |
| Research & Projects | `research/index.qmd` |
| Teaching | `teaching/index.qmd` |
| Photo | `assets/` (point `index.qmd` at your file) |
| CV PDF | `cv/cv.pdf`, then uncomment the link in `cv/index.qmd` |

To add a page, create `newpage/index.qmd` and add it to `navbar` in `_quarto.yml`.

## Publishing

Pushes to `main` build and deploy automatically via
`.github/workflows/publish.yml`. One-time setup: **Settings → Pages → Source → GitHub Actions**.
