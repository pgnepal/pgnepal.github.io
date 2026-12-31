# Prakash Giri — Personal Research Site (Quarto)

Minimalist research lab website built with [Quarto](https://quarto.org/) and live at **[https://pgnepal.github.io/](https://pgnepal.github.io/)**. Features light/dark themes, Tufte-style margin notes, KaTeX math, interactive ObservableJS simulations, and automated GitHub Pages deployment.

## Local Preview

```bash
export PATH="$HOME/.local/bin:$PATH"
quarto preview
```

## Build Static Site

```bash
export PATH="$HOME/.local/bin:$PATH"
quarto render
```

The rendered site is output to `_site/`.

## Adding a New Research Note

1. Create a folder under `research/`, e.g. `research/09-new-topic/index.qmd`.
2. Add YAML front matter (`title`, `subtitle`, `author`, `date`, `categories`, `description`).
3. Run `quarto render` locally to verify, then commit and push to `main`. GitHub Actions (`.github/workflows/publish.yml`) deploys automatically.
