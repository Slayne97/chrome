<p align="center"><img src="img/banner.svg" alt="chrome"></p>

Chrome is cyberpunk imagined in monochrome: a near-black colour palette for
editors, terminals and prompts. The name holds both halves, the chrome of
cybernetic implants and the chrome in monochrome. It began as a grade on a video
wallpaper and is now its own thing.

The main focus is quiet. Structure is drawn with lightness alone, so nothing a
window is built from carries any hue. What colour there is gets spent on meaning:
one accent for syntax, six muted pairs for the terminal, three loud diagnostics.

Palette
-------

### Dark

![Palette dark](img/palette-dark.svg)

### Light

![Palette light](img/palette-light.svg)

The dark greys are named for where they live in the wallpaper: the night around
her first, then her skin, from `SHADE` up to `CHROME`. The light ones are the city
sky by day.

Every value is typed once, in [`chrome.toml`](chrome.toml). `scripts/ricetheme`
builds every theme and image from it; nothing generated is edited by hand.

Themes
------

Every theme is one backdrop crossed with one accent.

|            | Neon                 | Mono                 |
|------------|----------------------|----------------------|
| **Heavy**  | `Chrome Heavy Neon`  | `Chrome Heavy Mono`  |
| **Medium** | `Chrome Medium Neon` | `Chrome Medium Mono` |
| **Light**  | `Chrome Light Neon`  | `Chrome Light Mono`  |

- **Heavy:** the editor sits on `VISOR`, the second-darkest grey.
- **Medium:** Heavy shifted one grey up, so the editor sits on `ALLEY`.
- **Light:** the same steps on the daylight greys. The editor sits on `SMOG`, held at L\* 84 because a whiter bed glared.
- **Neon:** cyberpunk green, the one colour that glows. It marks syntax and anything you can act on.
- **Mono:** no hue at all; the accent glints where Neon glows. Literals and types separate by lightness and italics.

Each theme exists for VS Code, Konsole and KDE Plasma, under [`themes/`](themes).
Konsole has three schemes, not six: terminal colours do not change with the accent.

Rules
-----

The feel that stays, however the values get tuned:

1. **Structure has no hue.** Backgrounds, tabs, borders, inputs and rules are grey on grey, separated by lightness alone.
2. **It lives in the shadows.** Half the greys sit at L\* 20 or darker, so a two-point step reads as an edge and a border needs no line.
3. **Colour is an event.** Hue marks something to read or act on (syntax, a button, an error), never a surface.
4. **Nothing glows except Neon,** and Neon is rationed.
5. **Errors stay visible.** Diagnostics keep their colour even in Mono: an invisible error costs more than purity.

Install
-------

Copy, don't link. Konsole and Plasma rewrite these files by renaming a temp file
over them, which silently turns a symlink into a regular file.

    cp -r themes/vscode/chrome-theme       ~/.vscode/extensions/
    cp themes/konsole/Chrome*.colorscheme  ~/.local/share/konsole/
    cp themes/plasma/Chrome*.colors        ~/.local/share/color-schemes/

Then pick a theme in VS Code's theme picker, a Konsole profile, or System Settings →
Colors. On WSL, VS Code keeps extensions in `~/.vscode-server/extensions` instead.

To change a colour, edit `chrome.toml`, run `scripts/ricetheme`, and copy again.

Origin
------

Chrome started as a grade: the *Synthwave Dreamwave Girl* live wallpaper, pushed
through one tone curve until it felt right.

### Before

![The original wallpaper](img/origin-before.jpg)

### After

![The same frame, graded](img/origin-after.jpg)

The curve:

    0/#06080E   0.25/#262B30   0.6/#8E9298   1/#EFF2F5

Ten greys were read off that curve at points picked by eye, close together in the
darks and far apart in the lights, then frozen. That is where the uneven spacing
comes from. Everything else (the accents, the terminal colours, the light twins)
came later and was built around the greys.

The curve is still the look: `scripts/ricechrome FILE` grades any image or video
with it, and needs `ffmpeg`. Every grey is matched back to a part of the graded
frame. The text greys are her skin: `CHROME` her lit left cheek, `PLATINUM` her
chin, `TITANIUM` her right cheek in half-light, `SMOKE` the turn of her neck, `SHADE`
the shadow on it. The surfaces are what surrounds her: `VOID` her hair, `VISOR` the
visor, `ALLEY` the city to her left, `STRAND` her hair where it catches light,
`STEEL` the city to her right.
