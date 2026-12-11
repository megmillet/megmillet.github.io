# megmillet.github.io

Quarto source for <https://megmillet.github.io>.
Structure adapted from [fjhickernell.github.io](https://github.com/fjhickernell/fjhickernell.github.io).

## Use this website template

You can copy this Quarto site for your own published website. Start by
[forking the repository](https://github.com/megmillet/megmillet.github.io/fork)
or cloning it:

```bash
git clone https://github.com/megmillet/megmillet.github.io.git
cd megmillet.github.io
```

Install [Quarto](https://quarto.org/docs/get-started/), update the site
metadata and pages for your own content, then preview with `quarto preview`.
To publish, enable **GitHub Actions** as the source under **Settings → Pages**
in your repository and push to `main`.

See the [website template guide](https://megmillet.github.io/template/) for
step-by-step instructions.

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
| Website template guide | `template/index.qmd` |
| Photo | `assets/` (point `index.qmd` at your file) |
| CV PDF | `cv/cv.pdf`, then uncomment the link in `cv/index.qmd` |

To add a page, create `newpage/index.qmd` and add it to `navbar` in `_quarto.yml`.

## Publishing

Pushes to `main` build and deploy automatically via
`.github/workflows/publish.yml`. One-time setup: **Settings → Pages → Source → GitHub Actions**.
