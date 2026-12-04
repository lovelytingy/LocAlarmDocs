# LocAlarmDocs

Public documentation, legal policies, and GitHub Pages site for **[LocAlarm](https://github.com/lovelytingy/LocAlarm)** — a privacy-first Android location-based alarm app.

Live site (GitHub Pages): **https://lovelytingy.github.io/LocAlarmDocs/**

## Pages

| Page | Web (HTML) | Markdown |
| --- | --- | --- |
| Home | [index.html](index.html) | [index.md](index.md) |
| About | [about.html](about.html) | [about.md](about.md) |
| Privacy Policy | [privacy-policy.html](privacy-policy.html) | [privacy-policy.md](privacy-policy.md) |
| Terms of Service | [terms.html](terms.html) | [terms.md](terms.md) |

## GitHub Pages Configuration

- Uses [.github/workflows/pages.yml](.github/workflows/pages.yml) (`actions/checkout@v7` with SHA-256 support, `actions/configure-pages@v6`, `actions/upload-pages-artifact@v5`, `actions/deploy-pages@v5`) to publish the static site on pushes to `main`.
- Includes `.nojekyll` so static HTML pages (`index.html`, `about.html`, `privacy-policy.html`, `terms.html`) and `styles.css` are served directly even when deploying from the `main` branch root.

## Submodule Usage

This repository is mounted at `docs/` inside the main [LocAlarm](https://github.com/lovelytingy/LocAlarm) repository:

```bash
git submodule update --init --recursive
```

## Contact

For questions, feedback, or privacy inquiries, email **lovelytingy+localarm@gmail.com**.
