# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a static personal portfolio website for Shreyas Sakhalkar, hosted on GitHub Pages. It has no build system, package manager, or framework — just plain HTML and CSS.

## Development

There are no build, lint, or test commands. To preview the site locally, open `index.html` directly in a browser or use any static file server:

```bash
python3 -m http.server 8080
```

Changes pushed to the main branch are automatically deployed via GitHub Pages.

## Architecture

- `index.html` — single-page portfolio with a header, bio section, and a 4-card project grid
- `css/style.css` — all styling; uses CSS Grid (2-col desktop, 1-col mobile < 700px), Google Fonts (`Playfair Display`), and a dark blue / cream / orange color palette

**Note:** `index.html` references a `reset.css` that does not exist in the repo. This causes a 404 but does not break the page visually.

## External Dependencies

Loaded from CDNs at runtime (no local copies):
- Google Fonts — `Playfair Display`
- Images — linked directly from external URLs
