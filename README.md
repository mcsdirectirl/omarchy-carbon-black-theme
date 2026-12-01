# Carbon Black

An Omarchy theme built from faceted carbon: near-black graphite surfaces, ash-grey
type, and exactly one lime shard of accent — the same single green facet that
lights up the wallpaper.

Dark mode only.

## Install

```bash
git clone https://github.com/mcsdirectirl/omarchy-carbon-black-theme.git ~/.config/omarchy/themes/carbon-black
omarchy theme set carbon-black
```

Or copy the folder in and pick **Carbon Black** from `Super + Space` → Setup → Style → Theme.

## Palette

| Role | Hex | |
| --- | --- | --- |
| accent | `#A3E635` | lime shard — borders, active bar, links, selections |
| background | `#0E100E` | carbon |
| dark / darker | `#080A08` / `#000000` | recessed surfaces |
| lighter background | `#1A1D19` | cards, popovers, hovered rows |
| selection | `#232A1C` | lime-tinted charcoal behind selected text |
| foreground | `#D6DAD2` | ash |
| muted | `#5B6253` | comments, dividers, placeholders |
| red / yellow / green | `#E5484D` / `#E8C547` / `#A3E635` | ANSI 1 / 3 / 2 |

The accent is deliberately rare: everything else is a grey, so a focused window
border or an active workspace reads at a glance.

Contrast: foreground on background **13.5:1**, accent on background **12.7:1**,
muted on background **3.0:1** (de-emphasised by design), text on selection **10.4:1**.

## What's in here

```
colors.toml      the palette — everything else is generated from it
btop.theme       hand-written btop colours
backgrounds/     three wallpapers, a collage set (Super + Ctrl + Space)
preview.png      thumbnail for the theme picker
icons.theme      GTK icon set (Yaru-olive)
keyboard.rgb     lime for supported RGB keyboards
```

Everything else — terminal, Hyprland borders, waybar, notifications, OSD, lock
screen, Neovim, Chromium, VSCode, Obsidian — is rendered by Omarchy from
`colors.toml`.

## Notes

- Terminal and editor cursors use `bright_foreground` (`#F7F9F2`), so the block
  cursor stays legible against both carbon and selection.
- `green` and `accent` are the same lime; status messages, git additions and
  active UI share one colour instead of drifting.
- `darker_background` is true black so Hyprland gaps and fullscreen letterboxing
  disappear into the display.

## License

MIT — see [LICENSE](LICENSE). Wallpapers generated for this theme.
