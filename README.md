---
Title: Sobchak Security Website
Date: 2026-11-30
Comment: Static placeholder website hosted on GitHub Pages for static.sobchak-security.com.
Keywords:
  - github-pages
  - static-site
  - sobchak-security
Organization: Sobchak Security
Style: terse
Depth: overview
Audience: mid
Diagrams: none
---

# Sobchak Security Website

This repository hosts the static website for `https://static.sobchak-security.com` using GitHub Pages.

## Repository layout

| Path | Purpose |
| --- | --- |
| `site/index.html` | Sole static file served by GitHub Pages (`Under construction`). |
| `.github/workflows/deploy-pages.yml` | GitHub Actions workflow that packages and deploys `./site` to GitHub Pages. |
| `README.md` | Repository overview and operational contract. |
| `AGENTS.md` | Agent-focused project context and invariants. |
| `CLAUDE.md` | Relative symlink to `AGENTS.md`. |

## Contracts

- The canonical Git remote is `ssgh:sobchak-security/website.git`.
- The site MUST serve only `site/index.html`.
- Deployments MUST use the GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) with the repository's GitHub Pages source set to **GitHub Actions**.
- The custom domain `static.sobchak-security.com` MUST be configured in **Settings > Pages** on GitHub, with **Enforce HTTPS** enabled.
- The apex domain `sobchak-security.com` MUST NOT point to GitHub Pages (the non-`www` subdomain `static` avoids GitHub Pages' automatic apex pairing).
- Repository files outside `site/` MUST NOT be published to GitHub Pages.

## Deployment

Pushing to the `main` branch triggers `.github/workflows/deploy-pages.yml`. You can also trigger a deployment manually from the **Actions** tab using `workflow_dispatch`.

```sh
git push origin main
```

## Local preview

Serve the `site/` directory locally with Python's built-in HTTP server:

```sh
python3 -m http.server 8000 --directory site
```

Open `http://localhost:8000` in a browser to verify the page.
