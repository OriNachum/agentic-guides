# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Jekyll site at **agentic-guides.com** — a curated directory of guides for agentic development. Hosted on GitHub Pages via GitHub Actions.

## Commands

```bash
bundle install                # Install Ruby dependencies
bundle exec jekyll serve      # Local dev server at localhost:4000
bundle exec jekyll build      # Build static site to _site/
```

## Architecture

- Standard Jekyll structure: `_layouts/`, `_guides/`, `assets/`, `_config.yml`
- Layout chain: `post.html` → `default.html`
- Guide data lives in `_guides/` collection (front matter only, `output: false`)
- Homepage renders guide cards from the `_guides` collection
- Dual-theme CSS in `assets/css/style.css` — warm cream light theme (default) and dark mode, toggled via `data-theme="dark"` on `<html>`, persisted in localStorage
- CSS custom properties (`--bg`, `--surface`, `--border`, `--text`, `--text-muted`, `--heading`, `--accent`, `--accent-hover`) drive both themes
- Fonts: Inter (body), Fira Code (mono). Accent color: `#D97706` (warm amber)
- Content licensed CC BY 4.0

## Plugins

- `jekyll-feed` — generates `/feed.xml` (RSS/Atom)
- `jekyll-sitemap` — generates `/sitemap.xml`
- `jekyll-seo-tag` — injects `<meta>` and Open Graph tags via `{% seo %}`

## Guide Front Matter

```yaml
---
title: "Guide Title"
description: "Short description of the guide"
site_url: "https://guide-url.com"
repo_url: "https://github.com/user/repo"
tags: [tag1, tag2]
---
```

## Key Files

- `llm.txt` — agent-accessible site description (llmstxt.org spec)
- `robots.txt` — crawl directives + sitemap pointer
- `404.html` — custom 404 page
- `tags.html` — tag listing page (pure Liquid)
- `.github/workflows/pages.yml` — GitHub Actions deployment workflow
