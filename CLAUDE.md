# CLAUDE.md

Chrome: one colour palette and the themes built from it. Local git repo, no remote yet.
It left `~/repos/Slayne97/dotfiles` on 2026-11-02; history before that lives there.

## What is edited by hand

| Path | What | Hand-edited? |
|---|---|---|
| `chrome.toml` | every colour, typed once: hex + role | **yes — the source of truth** |
| `README.md` | intention, the five Rules, origin | yes |
| `scripts/ricetheme` | builds `themes/` from the toml, then runs `swatches` | yes |
| `scripts/swatches` | draws `img/*.svg` from the toml | yes |
| `scripts/ricechrome` | grades an image or video with the original curve; needs `ffmpeg` | yes |
| `themes/`, `img/*.svg` | generated | **never** — the next `ricetheme` overwrites it |

`ricetheme` deletes every `.json` in `themes/vscode/chrome-theme/themes/` before writing.
The scripts are run from the repo (`scripts/ricetheme`), never put on `$PATH`.

## The feel is fixed

The README's five Rules define the palette. A tweak that breaks one is wrong even if it
looks better. Store only hex, role and `source` in the toml; L\* and contrast are computed.
Every grey is matched to a part of the wallpaper; `source` names the part. Keep the
dark steps at 2 L\* or more where a surface sits on another, or the edge disappears.

## Changing a colour

1. Edit `chrome.toml`.
2. If it has a `_DAY` twin, re-derive the twin: same OKLCH hue and chroma, lightness lowered until it hits the target below on `SMOG`. Twins never update themselves.
3. Run `scripts/ricetheme` and commit the toml, `themes/` and `img/` together.
4. If it is one of the bar greys (`STRAND`…`PLATINUM`, `CHROME`, `VOID`), dotfiles' `themes/starship/chrome.toml` and `themes/statusline/chrome.sh` hard-code it. Update both.

| Twin | Target on `SMOG` |
|---|---|
| `NEON_DIM_DAY` / `NEON_DAY` / `NEON_BRIGHT_DAY` | 4.6 / 6.0 / 7.6:1 |
| `SHADE_DAY` / `SMOKE_DAY` / `TITANIUM_DAY` | 5.5 / 3.8 / 2.4:1 |
| `ANSI_*_DAY` / `ANSI_*_HI_DAY` | 5 / 7.5:1 — bright is darker, since VS Code draws bold in bright |
| `ERROR_DAY`, `WARN_DAY`, `OK_DAY` | 4.6:1, the most yellow and green reach before turning brown |
| `GIT_DELETED_DAY` / `GIT_MODIFIED_DAY` / `GIT_ADDED_DAY` | 4.1 / 4.6 / 4.6:1 |

## Rules in the code

- Text colour comes from the backdrop's mode through `INKS`. Never put a ramp colour like `p.PLATINUM` straight into `build()`, `kde_scheme()` or the Konsole loop: right in dark, wrong in light.
- The ramp is unevenly spaced on purpose: `VOID`→`STEEL` steps +1.3, +2.4, +4.5, +8.6 L\*, `SHADE` upward +16, +12, +16, +7.
- Plasma runs opposite to an editor: `bed` is View, `raise1` Window, `raise2` Button.

## Naming

The display name is `Chrome <Backdrop> <Accent>`, e.g. `Chrome Medium Neon`. `kdeglobals` and VS Code's `workbench.colorTheme` store that string, so **it never changes** — renaming silently unselects the theme.

Colour names follow the wallpaper: dark greys are named for their `source`, the night around her (`VOID`…`STEEL`)
then her skin (`SHADE`…`CHROME`). Light surfaces are the daylight sky, light-mode twins end in `_DAY`. Names that state a role (`NEON`, `ANSI_*`, `ERROR`, `GIT_*`) stay plain.

Filenames follow each app, and getting one wrong breaks resolution:

| Path | Convention | Why |
|---|---|---|
| `themes/plasma/` | `Chrome Heavy Mono.colors` | the file's `Name=` is the display name |
| `themes/konsole/` | `ChromeHeavy.colorscheme` | a profile's `ColorScheme=` key **is** the stem |
| `themes/vscode/` | `chrome-heavy-mono-color-theme.json` | `package.json` `label` carries the display name |

Konsole has three schemes, not six: ANSI does not vary with the accent.

## Installing

Copy, never link: Konsole and KConfig rewrite these files by renaming a temp file over them, which turns a symlink into a regular file. The README has the commands. A live copy may drift from `themes/`; the repo wins.

## Verifying a change

```bash
scripts/ricetheme && git status --short   # only the expected themes/ and img/ files should change
```
