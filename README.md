# Agro Punk

> *Farm machinery, gone feral. Storm light over the fields, greenhouses glowing in the rain.*

A dark, moss-and-olive theme for [Omarchy](https://omarchy.org), built around a set of
original painterly wallpapers: abandoned drones, a combine harvester left in the
wheat, a radio tower over ploughed fields, and greenhouses growing on a rusted
elevated railway.

![Agro Punk desktop](preview.png)

## Install

```bash
omarchy theme install https://github.com/dankunk/omarchy-agro-punk-theme
```

Or open the Omarchy menu (`Super + Space`), choose **Install › Style › Theme**, and
paste the URL above.

Cycle through the wallpapers with `Super + Ctrl + Space`, or:

```bash
omarchy theme bg next
```

## Wallpapers

![The Agro Punk wallpapers](screenshots/wallpapers.webp)

| # | File | Scene |
|---|---|---|
| 1 | `1-greenhouse.jpg` | A lit greenhouse on a wet back road (default) |
| 2 | `2-harvester.jpg` | A combine harvester left standing in the wheat |
| 3 | `3-drone.jpg` | A crop drone grounded and overgrown in the field |
| 4 | `4-tower.jpg` | A radio tower with green beacons over ploughed rows |
| 5 | `5-railway.jpg` | Greenhouses on an elevated railway above a rainy street |
| 6 | `6-omarchy.png` | The Omarchy wordmark in the theme's accent |
| 7 | `7-omarchy-mark.png` | The Omarchy mark in the theme's accent |

The illustrations are 3840×2400 (16:10) JPEGs at quality 92 with full chroma, so they
stay sharp on 4K and 16:10 laptop screens while keeping the download around 10 MB.

## Palette

The palette was pulled from the wallpapers with [Aether](https://github.com/bjarneo/aether)
and refined in Aether. Omarchy builds every app's colors from [`colors.toml`](colors.toml):
terminals, Neovim, btop, the shell, Hyprland borders, the boot splash, the login screen
and the rest.

| Role | Color | |
|---|---|---|
| Background | `#090d02` | Near-black with a green cast |
| Foreground | `#b6bbaf` | Lichen grey, 10:1 on the background |
| Accent | `#7da943` | Greenhouse moss |
| Selection | `#22251b` | |
| Cyan | `#53aa72` | Beacon green |
| Red / Yellow / Green | `#917d14` / `#768140` / `#9e9621` | Rust gold, olive, wheat |

**A note on terminal colors:** the whole palette stays in greens, olives and golds, so
there's no true red. Errors and deleted lines in `git diff` show up as a rusty gold
rather than red. If you want them to stand out more, Git can add a style:

```bash
git config --global color.diff.old "red bold"
```

## Keyboard backlight

The theme ships a [`keyboard.rgb`](keyboard.rgb) of `#1f5200`, a dim, deep field green.
Omarchy applies it automatically on supported RGB keyboards: ASUS ROG (through
`asusctl`), Razer laptops, and the Framework Laptop 16.

On ASUS and Razer keyboards the color is sent as-is, so the dark value really dims the
keys. The Framework 16 uses only the hue and saturation, at full brightness. To try
another shade on an ASUS keyboard before changing the file:

```bash
asusctl aura effect static -c 1f5200
```

## Lock screen

![Agro Punk disk-unlock screen](preview-unlock.png)

The disk-unlock screen shows the OMARCHY wordmark in the theme's moss green
(`#7da943`) on its near-black background. On Omarchy 4 the boot splash draws this
from `colors.toml`. The theme also ships `unlock.png` and `preview-unlock.png`, so
Omarchy 3 installs list it under **Style › Unlock**.

## What's included

- `colors.toml`: the palette
- `keyboard.rgb`: the keyboard backlight color
- `backgrounds/`: five illustrated wallpapers and two Omarchy logo wallpapers
- `unlock.png`, `preview-unlock.png`: the green OMARCHY wordmark for the unlock screen
- `preview.png`: the theme picker preview
- `screenshots/`: the omarchy.org gallery image and the wallpaper overview

## License

The theme files and the wallpapers are released under the [MIT License](LICENSE).
