# Contributing to Foxnet Web

Thank you for your interest in contributing to **Foxnet Labs** (`https://foxnet.live`). This repository contains the static website source for the `foxnet.live` apex domain.

## Scope & Repository Layout

There is no build step or bundler; files are served directly as static assets:

- `index.html` — Main landing page for `https://foxnet.live/`
- `foxnet.md` / `index.md` — Markdown mirror of the site overview
- `sitemap.xml` — Sitemap for search indexers
- `.well-known/security.txt` — Security contact metadata
- `robots.txt` / `ROBOTS.txt`, `llms.txt`, `AGENTS.md` — Site operations and crawler/canary policy files (please avoid modifying these unless specifically requested)

## Sibling Repositories

Changes to subdomains or underlying software belong in their respective repositories under [`Foxnet-Lab`](https://github.com/Foxnet-Lab):

- **X-NIX OS:** [Foxnet-Lab/XNetOS](https://github.com/Foxnet-Lab/XNetOS)
- **Web Installer (`flash.foxnet.live`):** [Foxnet-Lab/xnix-web-installer](https://github.com/Foxnet-Lab/xnix-web-installer)
- **Apps:** [Foxnet-Lab/Agora](https://github.com/Foxnet-Lab/Agora), [Foxnet-Lab/shellbox](https://github.com/Foxnet-Lab/shellbox), [Foxnet-Lab/switchboard](https://github.com/Foxnet-Lab/switchboard), [Foxnet-Lab/aiope](https://github.com/Foxnet-Lab/aiope)

## Local Preview & Standards

Preview changes locally from the repository root:

```bash
python3 -m http.server 8000
```

When editing `index.html` or documentation:

1. Keep HTML, CSS, and JavaScript self-contained with zero third-party analytics, trackers, or external runtime dependencies.
2. Verify layout and readability on both desktop and mobile viewports (no overlapping text or horizontal overflow).
3. Check that all `https://github.com/Foxnet-Lab/...` and `https://*.foxnet.live` links resolve cleanly.

## Pull Request & Commit Guidelines

1. Fork the repository and create a branch from `main`.
2. Use concise, descriptive commit messages (e.g., `fix(web): ...`, `feat(web): ...`, `docs: ...`).
3. Include before/after screenshots for visual or layout changes to `index.html`.
4. Never commit credentials, API keys, or server-local configuration files.

## Reporting Security Issues

Please do **not** open public GitHub issues for security vulnerabilities. Report them privately to `admin@foxnet.live` as listed in [`/.well-known/security.txt`](https://foxnet.live/.well-known/security.txt).
