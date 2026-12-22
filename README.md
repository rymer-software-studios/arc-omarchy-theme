# Arc Omarchy

A dark, blueprint-style [Omarchy](https://omarchy.org/) theme from Arc Digital.
Near-black surfaces, a dot grid, and the Arc palette: red, yellow and blue on warm neutrals.

![Arc Omarchy preview](preview.png)

## Install

```bash
omarchy theme install https://github.com/rymer-software-studios/arc-omarchy-theme.git
```

The install applies the theme straight away. Omarchy names it after the repo, so it appears
as **Arc Omarchy** in the theme list; switch back to it later with `omarchy theme set "Arc Omarchy"`.

## Backgrounds

Eight backgrounds ship with the theme. Cycle through them with `omarchy theme bg next`.

| File | Description |
| --- | --- |
| `1-omarchy-typed.mp4` | "OMARCHY" typed out with a blinking block cursor, at randomised speeds |
| `2-omarchy.png` | Static "OMARCHY" frame |
| `3-arc-digital-typed.mp4` | "ARC DIGITAL" typed out the same way |
| `4-arc-digital.png` | Static "ARC DIGITAL" frame |
| `5-neon-3.png` | Drafting-style top-down M.2 NVMe SSD schematic |
| `6-astra-1.png` | Drafting-style exploded processor view |
| `7-astra-3.png` | Drafting-style orbit projection |
| `8-astra-flow.png` | Drafting-style flow diagram of an agentic engineering setup |

Backgrounds 5-8 are 5160x2160 (21.5:9), with the dot grid and background running full-bleed across the canvas. All schematics, labels and framing sit inside a centered 3024x1964 safe zone, so nothing is clipped on 3440x1440 ultra-wide, 16:9 or MacBook (3024x1964) displays. Their SVG sources are in `backgrounds/src/`.

Delete the files you don't want from `backgrounds/` (or from
`~/.config/omarchy/themes/arc-omarchy/backgrounds/` after installing).

## Lock screen

`unlock.png` is the "ARC DIGITAL" wordmark shown on the lock screen; `preview-unlock.png` is a mockup of it.

## Palette

| Role | Hex |
| --- | --- |
| Background | `#111111` |
| Foreground | `#f0f0ee` |
| Accent / blue | `#457df3` |
| Red (selection) | `#e10600` |
| Yellow | `#ffd500` |
| Muted | `#5c5c5c` |

Everything else is in [`colors.toml`](colors.toml). Omarchy generates the terminal, editor
and app configs from it.

## Credits

Backgrounds are set in [IBM Plex Mono](https://github.com/IBM/plex) (SIL Open Font License 1.1).

## License

[MIT](LICENSE)
