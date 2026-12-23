# RN0H.github.io

Public site: [https://rn0h.github.io/](https://rn0h.github.io/)

## Site map

| Section | Description |
|--------|-------------|
| [index.html](index.html) | **Home** — portfolio: research, projects, experience, builds, contact |
| [academia/index.html](academia/index.html) | Research, experience, projects, publications |
| [media/](media), [fonts/](fonts) | Images, videos and font used by the home page |

Branches **master** and **new_website** can stay in sync; merge into **master** for the default GitHub Pages branch if you use branch-based publishing.

## GitHub Pages with Actions

1. Repository **Settings → Pages → Build and deployment → Source**: choose **GitHub Actions**.
2. Pushes to `master` (and `new_website` if listed in the workflow) run [`.github/workflows/pages.yml`](.github/workflows/pages.yml): install dependencies, upload the full site as the Pages artifact.

## Layout

| Path | Role |
|------|------|
| [`index.html`](index.html) | Home page (self-contained HTML, CSS and JS) |
| [`style.css`](style.css) | Unused by the current home page |
| [`stylesheet.css`](stylesheet.css) | Academia page styling |
