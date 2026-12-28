# Prakash Giri — Personal Research Site (Quarto)

Minimalist research lab website built with [Quarto](https://quarto.org/) featuring light/dark themes, Tufte-style margin notes, KaTeX math, interactive ObservableJS simulations, and automated GitHub Pages publishing.

## Local Preview

```bash
# Ensure Quarto is on PATH (installed to ~/.local/bin/quarto)
export PATH="$HOME/.local/bin:$PATH"

quarto preview
```

## Build Static Site

```bash
quarto render
```

The rendered site is output to `_site/`.

## Adding a New Research Note

1. Create a folder under `research/`, e.g. `research/02-market-residualized-clustering/index.qmd`.
2. Add YAML front matter (`title`, `subtitle`, `date`, `categories`, `description`).
3. Run `quarto preview` to verify locally, then commit and push to `main`.

## Publishing to GitHub Pages

1. Update `site-url` in `_quarto.yml` and your GitHub/LinkedIn links in `_quarto.yml` and `about.qmd`.
2. Create a GitHub repository (e.g., `research-site` or `<username>.github.io`) and push this repo to `main`.
3. In GitHub repo **Settings → Pages → Source**, select **GitHub Actions**.
4. Every push to `main` automatically builds and deploys via `.github/workflows/publish.yml`.
