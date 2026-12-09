# OLED Rainbow

A dark Obsidian theme built for OLED screens: a pitch-black canvas, high-contrast text, and color reserved for meaning — callouts, syntax, links, tags, and highlights. Everything else stays dark. Sharp, square corners throughout.

Inspired by the pitch black of OLED themes and the meaningful, per-type coloring of vanilla AMOLED callout blocks.

## Features

- True black (`#000000`) editor background for deep contrast on OLED displays
- Near-white body text with muted/faint steps for hierarchy only
- A single blue accent for links, interactive elements, and tags
- Callouts colored by meaning: blue notes, green tips/success, amber warnings, red danger/failure, etc., as a translucent wash with a colored edge on black
- Syntax highlighting with a restrained, readable palette on black
- Yellow `==highlight==`, blue text selection, dark code blocks one step above the canvas
- Square corners and square icon strokes

## Installation

1. Download `manifest.json` and `theme.css` from the latest [release](../../releases).
2. Copy them into your vault's `.obsidian/themes/OLED Rainbow/` folder.
3. In Obsidian, go to **Settings → Appearance → Themes** and enable **OLED Rainbow**.

## Development

```bash
npm install
npm run lint
```
