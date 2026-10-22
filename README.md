# RN0H.github.io

Public site: [https://rn0h.github.io/](https://rn0h.github.io/)

## Site map

| Section | Description |
|--------|-------------|
| [index.html](index.html) | **Home** — links to Academia and Portfolio (Figma) |
| [academia/index.html](academia/index.html) | Research, experience, projects, publications |
| Portfolio | Interactive **Figma** prototype (external) |

Branches **master** and **new_website** can stay in sync; merge into **master** for the default GitHub Pages branch if you use branch-based publishing.

## GitHub Pages with Actions

1. Repository **Settings → Pages → Build and deployment → Source**: choose **GitHub Actions**.
2. Pushes to `master` (and `new_website` if listed in the workflow) run [`.github/workflows/pages.yml`](.github/workflows/pages.yml): install dependencies, upload the full site as the Pages artifact.

## Layout

| Path | Role |
|------|------|
| [`index.html`](index.html) | Home hub |
| [`style.css`](style.css) | Dark theme for home |
| [`stylesheet.css`](stylesheet.css) | Academia page styling |
