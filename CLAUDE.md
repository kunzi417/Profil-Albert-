# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A minimal static personal profile website for Alberto — a self-taught developer learning to code from an Android phone. The site is written in plain HTML and CSS with no build tools, frameworks, or dependencies.

## Structure

- `index.html` — single-page profile: introduction, hobbies list, GitHub link
- `style.css` — dark-themed styles linked from `index.html`

## Development

No build step, no package manager, no toolchain. Open `index.html` directly in a browser to preview changes.

To serve locally with a simple HTTP server:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000`.

## Conventions

- Language: Indonesian (Bahasa Indonesia) — keep all user-visible text in Indonesian.
- Color palette: dark background `#0a0a0f`, text `#e8e8f0`, green headings `#00ff88`, blue subheadings `#00ccff`, orange links `#ff6b35`.
- No JavaScript — keep the site pure HTML + CSS.
