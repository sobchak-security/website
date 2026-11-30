# AGENTS.md

Agent-oriented context and invariants for `sobchak-security/website`.

## Project overview

- **Purpose**: Minimal static website hosted on GitHub Pages for `https://static.sobchak-security.com`.
- **Canonical remote**: `ssgh:sobchak-security/website.git` (configured as `origin`).
- **Default branch**: `main`.

## Directory structure

- `site/index.html` — The only file packaged and served by GitHub Pages. Renders `"Under construction"`.
- `.github/workflows/deploy-pages.yml` — Official GitHub Pages Actions workflow (`checkout@v4`, `configure-pages@v5`, `upload-pages-artifact@v3`, `deploy-pages@v4`). Publishes `./site` only.
- `README.md` — Human-facing documentation (uses YAML frontmatter directives per repository Markdown standards).
- `AGENTS.md` — This file.
- `CLAUDE.md` — Relative symlink (`CLAUDE.md -> AGENTS.md`).

## Invariants

1. **Single served file**: Only `site/index.html` is served. Do not add extra assets, build artifacts, or documentation files inside `site/` unless the user explicitly expands the site.
2. **GitHub Actions Pages deployment**: Pages source is **GitHub Actions**, not a branch (`gh-pages` or `main` root). This prevents `README.md`, `AGENTS.md`, `CLAUDE.md`, and `.github/` from being served, and bypasses Jekyll completely (no `.nojekyll` needed).
3. **Custom domain**: `static.sobchak-security.com` is configured in GitHub repository **Settings > Pages** with **Enforce HTTPS** enabled (not via a `CNAME` file inside `site/`). The non-`www` subdomain is intentional so the apex domain `sobchak-security.com` does not need to point to GitHub Pages.
4. **Symlink integrity**: `CLAUDE.md` must remain a relative symlink to `AGENTS.md`. Edit `AGENTS.md` only; never replace `CLAUDE.md` with a regular file.
5. **Least privilege CI**: Keep workflow permissions scoped to `contents: read`, `pages: write`, and `id-token: write`.
