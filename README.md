<p align="center"><img src="img/banner.svg" alt="chrome"></p>

Chrome is a near-black, achromatic colour palette for editors, terminals and
prompts. It began as a monochrome grade on a video wallpaper and is now its own
thing.

The main focus is quiet. Structure is drawn with lightness alone, so nothing a
window is built from carries any hue. What colour there is gets spent on meaning:
one accent for syntax, six muted pairs for the terminal, three loud diagnostics.

Palette
-------

### Dark

![Palette dark](img/palette-dark.svg)

### Light

![Palette light](img/palette-light.svg)

Every value is typed once, in [`chrome.toml`](chrome.toml). The images are drawn
from it by `scripts/swatches`, never by hand.

Themes
------

Every theme is one backdrop crossed with one accent.

|            | Neon                 | Mono                 |
|------------|----------------------|----------------------|
| **Heavy**  | `Chrome Heavy Neon`  | `Chrome Heavy Mono`  |
| **Medium** | `Chrome Medium Neon` | `Chrome Medium Mono` |
| **Light**  | `Chrome Light Neon`  | `Chrome Light Mono`  |

- **Heavy:** the editor sits on `INK`, the second-darkest grey.
- **Medium:** Heavy shifted one grey up, so the editor sits on `SLATE`.
- **Light:** the same steps on the ash greys. The editor sits on `MIST`, held at L\* 84 because a whiter bed glared.
- **Neon:** cyberpunk green, the one colour that glows. It marks syntax and anything you can act on.
- **Mono:** the accent goes achromatic. Literals and types separate by lightness and italics instead of hue.

Each theme exists for VS Code, Konsole and KDE Plasma. Konsole has three schemes,
not six: terminal colours do not change with the accent.

Rules
-----

The feel that stays, however the values get tuned:

1. **Structure has no hue.** Backgrounds, tabs, borders, inputs and rules are grey on grey, separated by lightness alone.
2. **It lives in the shadows.** Half the greys sit at L\* 20 or darker, so a two-point step reads as an edge and a border needs no line.
3. **Colour is an event.** Hue marks something to read or act on (syntax, a button, an error), never a surface.
4. **Nothing glows except Neon,** and Neon is rationed.
5. **Errors stay visible.** Diagnostics keep their colour even in Mono: an invisible error costs more than purity.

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

The curve is history now. The ten greys reproduce it within 2/255 per channel, so
the palette can grade a new wallpaper on its own.
