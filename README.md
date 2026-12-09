# OLED Rainbow

A dark Obsidian theme built for OLED screens: a pitch-black canvas, high-contrast text, and color reserved for meaning — callouts, syntax, links, tags, and highlights. Everything else stays dark. Sharp, square corners throughout.

Inspired by
- https://community.obsidian.md/themes/pure-oled-rainbow
- https://community.obsidian.md/themes/vanilla-amoled-color

## Features

- True black (`#000000`) editor background for deep contrast on OLED displays
- Near-white body text with muted/faint steps for hierarchy only
- Rainbow headings: one bright, high-contrast hue per heading level (H1 red → H6 purple) on black
- A single blue accent for links, interactive elements, and tags
- Callouts colored by meaning: blue notes, green tips/success, amber warnings, red danger/failure, etc., as a filled block (40% by default, adjustable up to solid)
- File explorer folders in the accent color, files in normal text
- Left ribbon hidden by default (toggleable via Style Settings)
- Syntax highlighting with a restrained, readable palette on black
- Yellow `==highlight==`, blue text selection, dark code blocks one step above the canvas
- Square corners and square icon strokes

## Style Settings

If you have the [Style Settings](https://github.com/community-archive/obsidian-style-settings) plugin installed, the theme exposes:

- **Accent color** — links, tags, checkboxes, text selection and other interactive elements
- **Highlight color** — `==highlighted==` text
- **Callout fill strength** — fill opacity of the colored callout block (up to 100% solid)
- **Show ribbon** — toggle to show the left icon ribbon (hidden by default)
- **Rounded corners** — toggle to soften the sharp OLED edges

## Installation

1. Download `manifest.json` and `theme.css` from the latest [release](../../releases).
2. Copy them into your vault's `.obsidian/themes/OLED Rainbow/` folder.
3. In Obsidian, go to **Settings → Appearance → Themes** and enable **OLED Rainbow**.

## Development

```bash
npm install
npm run lint
```
