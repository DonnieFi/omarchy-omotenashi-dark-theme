# Omotenashi Dark

A dark [Omarchy](https://omarchy.org) theme: warm sumi ink with washi-paper text and a lifted vermilion accent.

It is the dark counterpart of [Omotenashi](https://github.com/DonnieFi/omarchy-omotenashi-theme). The light palette comes from the locked OM-SPEC-105 design tokens of [Omotenashi](https://forge.smol.ai/red/omotenashi). The source app has no dark mode, so every dark-mode colour here is newly derived and open for review.

## Install

```sh
omarchy theme install https://github.com/DonnieFi/omarchy-omotenashi-dark-theme
```

The same command is available as `omarchy-theme-install https://github.com/DonnieFi/omarchy-omotenashi-dark-theme`.

## Palette

| Key | Hex | Note |
| --- | --- | --- |
| `background` | `#1c1710` | warm sumi, derived from ink `#2c2416` |
| `dark_background` | `#16120d` | derived |
| `darker_background` | `#14100b` | derived |
| `lighter_background` | `#2c2416` | OM-SPEC-105 ink |
| `foreground` | `#f5f0e8` | OM-SPEC-105 washi |
| `bright_foreground` | `#faf7f0` | OM-SPEC-105 washi-elevated |
| `dark_foreground` | `#c4b8a5` | derived warm grey |
| `muted` | `#8b7d6b` | OM-SPEC-105 ink-subtle |
| `accent` | `#d9604f` | vermilion lifted to 4.86:1 on `#1c1710` |
| `red` | `#d9604f` | same as accent |
| `orange` | `#d99a6c` | warm clay |
| `yellow` | `#d9a441` | lifted amber |
| `green` | `#8fb08a` | lifted sage |
| `cyan` | `#7fa8a3` | muted ink teal |
| `blue` | `#86a3bf` | muted aizome indigo |
| `magenta` | `#b98aa3` | muted plum |
| `brown` | `#b08d6a` | warm brown |
| `selection` | `#3a3022` | derived |

The original vermilion `#c73e2b` is 3.52:1 on `#1c1710`, and `#d9533f` is 4.46:1, both under WCAG AA (4.5:1). `#d9604f` keeps the same hue and reaches 4.86:1.

## Wallpaper

`backgrounds/omotenashi-dark.png` is a dark-sumi companion made from the Omotenashi brand image (`assets/omotenashi.png` in the source repo). The tones are inverted through a warm ramp: the cream paper becomes warm sumi, the dark ink type becomes warm washi grey, and the vermilion marks and the red button with its label are kept. The lightest tones are capped at a warm grey so nothing glares on a dark desktop.

## License

MIT. See [LICENSE](LICENSE).
