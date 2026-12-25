# Avistar Website Design System

The single source of truth for the avistar.ai website: tokens, components, sections, page templates and every page, with code and previews at every screen size. The dashboard has its own system.

Live: https://avistar-designsystem.vercel.app (deployed by Vercel on every push to `main`).

## What is here

| Path | What it is |
|---|---|
| `index.html` | The design system site (open it in a browser, or visit the Vercel URL) |
| `ds/web-lib.js` | All documentation content and CSS (`window.AvWebDS`) |
| `tokens/tokens.css` | Tokens: primitive, responsive, component, semantic (`.aw-ink` / `.aw-paper`) and the page-scale block |
| `tokens/components.css` | Every `.aw-*` component class |
| `tokens/tokens.json` | The same tokens in W3C design token format |
| `assets/` | Images used by the previews, including full-page captures of every site page at 8 widths |
| `support.js` | Runtime that renders the page (shared with the main site) |

## Use the tokens

```css
@import './tokens/tokens.css';
@import './tokens/components.css';
```

Put `.aw-ink` or `.aw-paper` on each section; semantic tokens flip with the surface.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Source

Generated from the main site repository (`zeccopatel-byte/Avistar_site`), where the same file lives as `Website Design System Engineering - Avistar.dc.html`. Rebuild there and copy `ds/web-lib.js` and `index.html` here when the site changes.
