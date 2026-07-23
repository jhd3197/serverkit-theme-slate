# Slate — a ServerKit theme

![Slate on the ServerKit dashboard](preview.png)

A calm, professional **dark** theme for the [ServerKit](https://github.com/jhd3197/ServerKit) panel:
blue-gray surfaces, quiet borders, and a steel-blue accent. The boardroom-friendly dark mode.

| Body | Surface | Accent | Text |
|---|---|---|---|
| `#16191f` | `#1c2027` | `#6699cc` | `#e8ebef` |

## Install

**From this repo** — Settings → Preferences → Appearance → **Import theme**, then paste or upload
[`theme.json`](theme.json). Done — no restart, applies instantly.

**From the registry** — once published to
[`serverkit-themes`](https://github.com/jhd3197/serverkit-themes), it appears in the panel's
Theme Gallery with one-click install.

## Develop

A ServerKit theme is a single `theme.json` — a validated map of design-token names to values
(no code, no build step). The full token reference lives in the panel repo at `docs/THEMING.md`.
The fastest way to iterate is the panel's built-in **Theme Studio**
(Settings → Appearance → Create theme): start from this theme, tweak live, re-export.

This repo also doubles as a template: fork it, change `slug`/`name`/tokens, and you have your own
theme repo ready to submit to the registry via PR.

## License

MIT
