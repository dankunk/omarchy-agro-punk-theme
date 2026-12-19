# Agro Punk

> *Farm machinery, gone feral. Storm light over the fields, greenhouses glowing in the rain.*

A dark, earthy theme for [Omarchy](https://omarchy.org), built around a set of original
painterly wallpapers: abandoned drones, a combine harvester left in the wheat, a radio
tower over ploughed fields, and greenhouses growing on a rusted elevated railway. The
palette stays in moss, wheat and sage, with rust orange and storm blue saved for accents.

![Agro Punk desktop: cliamp's Ethereal visualizer and a palette summary over the greenhouse wallpaper](preview.png)

## Install

```bash
omarchy theme install https://github.com/dankunk/omarchy-agro-punk-theme
```

Or open the Omarchy menu (`Super + Space`), choose **Install › Style › Theme**, and
paste the URL above. Switch themes with `Super + Ctrl + T`, and keep it up to date with
`omarchy theme update`.

### Rounded corners

Agro Punk is made to be used with rounded window corners, as in the preview. A theme
installed from a repository can't set them, so turn them on yourself under
**Appearance › Window Corners › Rounded**, or:

```bash
omarchy hyprland corners rounded
```

## Wallpapers

![The Agro Punk wallpapers](screenshots/wallpapers.webp)

| # | File | Scene |
|---|---|---|
| 1 | `1-greenhouse.jpg` | A lit greenhouse on a wet back road (the default) |
| 2 | `2-harvester.jpg` | A combine harvester left standing in the wheat |
| 3 | `3-drone.jpg` | A crop drone grounded and overgrown in the field |
| 4 | `4-tower.jpg` | A radio tower with green beacons over ploughed rows |
| 5 | `5-railway.jpg` | Greenhouses on an elevated railway above a rainy street |
| 6 | `6-omarchy.png` | The Omarchy wordmark in the theme's accent |
| 7 | `7-omarchy-mark.png` | The Omarchy mark in the theme's accent |

Cycle through them with `Super + Ctrl + Space`, or `omarchy theme bg next`. The
illustrations are 3840×2400 (16:10) JPEGs at quality 92, sharp on 4K and 16:10 laptop
screens while keeping the whole download around 10 MB.

## Palette

The palette started from colors [Aether](https://github.com/bjarneo/aether) pulled from
the wallpapers and was then tuned by hand. Omarchy builds every app's colors from
[`colors.toml`](colors.toml): terminals, Neovim, VS Code, btop, the shell, Hyprland
borders, the boot splash and the login screen.

| Role | Color | |
|---|---|---|
| Background | `#0b0f06` | Olive black |
| Foreground | `#c2c6b0` | Lichen grey, 11:1 on the background |
| Accent / green | `#8aa84a` | Greenhouse moss |
| Yellow | `#c8b46a` | Wheat |
| Magenta | `#78a07a` | Sage, so keywords stay green |
| Red | `#c0623a` | Rust, for errors and deleted lines |
| Orange | `#d08a4a` | Burnt orange |
| Cyan | `#8fb4c8` | Rain-light blue |
| Blue | `#6181a8` | Storm navy |

Greens and wheat carry most of the text. Rust marks errors and removals, and the two
blues pick out imports, functions and parameters, so the screen stays grounded with a
few clear accents.

## Boot and unlock screen

Omarchy's boot splash, with its disk-unlock prompt, and the login screen take the
theme's background, foreground, accent and red, so they come up in olive black with the
OMARCHY wordmark in moss green. Nothing extra is needed.

## Keyboard backlight

The theme ships a [`keyboard.rgb`](keyboard.rgb) of `#1f5200`, a dim, deep field green.
Omarchy applies it automatically on supported RGB keyboards: ASUS ROG (through
`asusctl`), Razer laptops, and the Framework Laptop 16.

If you install from the theme marketplace, `keyboard.rgb` may not come along: the
marketplace only installs the palette, wallpapers and preview. The keys then take the
accent, `#8aa84a`, instead. Installing with the `omarchy theme install` command above
keeps it.

On ASUS and Razer keyboards the color is sent as-is, so the dark value really dims the
keys. The Framework 16 uses only the hue and saturation, at full brightness. To try
another shade on an ASUS keyboard:

```bash
asusctl aura effect static -c 1f5200
```

## What's included

- `colors.toml`: the palette
- `keyboard.rgb`: the keyboard backlight color
- `backgrounds/`: five illustrated wallpapers and two Omarchy logo wallpapers
- `preview.png`: the screenshot the theme switcher and the theme marketplace show
- `screenshots/`: a smaller gallery screenshot and the wallpaper overview

## License

The theme files and the wallpapers are released under the [MIT License](LICENSE).
