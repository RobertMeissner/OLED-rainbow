# OLED Rainbow — agent context

Dark Obsidian theme built for OLED screens: pitch-black canvas, high-contrast text,
color reserved for meaning. Sharp, square corners throughout.

## Stack

- **Type**: Obsidian theme (CSS only, no TypeScript)
- **Linting**: stylelint with `stylelint-config-obsidianmd`
- **Package manager**: npm

## Files

- `theme.css` — the main theme file (all styles)
- `manifest.json` — theme metadata (id, name, version, minAppVersion)
- `versions.json` — version compatibility mapping

## Commands

```bash
npm ci            # install
npm run lint      # stylelint **/*.css
npm run version   # bump version in manifest.json + versions.json
```

## CI/CD

- **Lint**: `.github/workflows/lint.yml` — stylelint on Node 22/24/26
- **Release**: `.github/workflows/release.yml` — tag-push creates draft release with manifest.json + theme.css
- **Automerge**: `.github/workflows/automerge.yml` — dependabot PRs auto-merge on green CI
- **Dependabot**: `.github/dependabot.yml` — daily (npm, github-actions)

## Conventions

- True black (`#000000`) for OLED benefit
- Color is semantic: callouts, syntax, links, tags, highlights
- Square corners by default (toggleable via Style Settings)
- CSS custom properties for Style Settings integration
