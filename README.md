<div align="center">

# Omarchy Cinque Lite

**Obsidian Carbon (`#0B0B0D`), Warm Pearl White (`#F2F0EC`), and Rosso Cinque (`#D90429` / `#E11D2E`) — the marketplace-compliant Lite edition of Omarchy Cinque (DHH Edition) for Arch Linux & Hyprland, built by Techaeris.**

[![Omarchy Theme](https://img.shields.io/badge/Omarchy-4.6%2B%20%2F%205.0-d90429?style=for-the-badge&labelColor=0b0b0d)](https://themes.omarchy.org/)
[![Mode: Dark OLED](https://img.shields.io/badge/Mode-Dark%20OLED-f2f0ec?style=for-the-badge&labelColor=0b0b0d)](#color-palette)
[![Wallpapers: 6 × 4K/5K](https://img.shields.io/badge/Wallpapers-6%20%C3%97%204K%2F5K-8e9299?style=for-the-badge&labelColor=0b0b0d)](#included-wallpapers)
[![Full Suite](https://img.shields.io/badge/Upgrade-Full%20Suite%20Repo-e11d2e?style=for-the-badge&labelColor=0b0b0d)](https://github.com/techaeris/omarchy-theme-cinque)
[![License: MIT](https://img.shields.io/badge/License-MIT-2a2c32?style=for-the-badge&labelColor=0b0b0d)](LICENSE)

<br />

<img src="preview.png" alt="Omarchy Cinque Lite Active Desktop Preview" width="100%" />

</div>

> [!IMPORTANT]
> ### Want the Complete Experience? Upgrade to the Full Suite
>
> This repository is the **Lite palette-only edition** (`cinque-lite`) built strictly for **`themes.omarchy.org`** marketplace rules (no scripts, hooks, cursors, or extra app configs).
>
> For the complete **Omarchy Cinque — DHH Edition** desktop experience—including custom **`CinqueCarbon`** XCursor & native SVG Hyprcursor packs, instrument-cluster **`hyprlock`** & QML lockscreen presets, **Waybar**, **Strata** file manager theme, **Starship** prompt, **Mako** notifications, full **`btop`** sync, custom **`fastfetch`** emblem, ASCII **screensaver**, all **20 native 5K wallpapers** with **adaptive 21:9 DP-7 ultrawide telemetry layouts**, and the **unified 5-hook theme-switch suite**—grab the full repository:
>
> - **Full Suite Repo:** **[github.com/techaeris/omarchy-theme-cinque](https://github.com/techaeris/omarchy-theme-cinque)**
> - **Techaeris Omarchy Themes Hub:** **[techaeris.com/omarchy-themes-github](https://techaeris.com/omarchy-themes-github/)**

---

## One-Line Marketplace Install

Install directly from the Omarchy theme registry or CLI (registers as **`cinque-lite`**):

```bash
omarchy theme install https://github.com/techaeris/omarchy-cinque-lite-theme
```

*(On older Omarchy CLI versions: `omarchy-theme-install https://github.com/techaeris/omarchy-cinque-lite-theme`)*

---

## Lite vs. Full Suite

| Feature | **Cinque Lite** *(This Repo)* | **[Cinque Full Suite](https://github.com/techaeris/omarchy-theme-cinque)** |
| :--- | :---: | :---: |
| Core Palette (`colors.toml`, `mode = "dark"`) | ✅ | ✅ |
| Omarchy Shell (`shell.toml`), `btop.theme` & `chromium.theme` | ✅ | ✅ |
| Curated Halo-Free 4K/5K Wallpapers | 6 plates | **20 native 5K plates** |
| Adaptive Multi-Monitor & 21:9 DP-7 Telemetry Wallpaper Renderer | — | ✅ |
| Custom **`CinqueCarbon`** Cursors (XCursor + SVG Hyprcursor) | — | ✅ |
| Instrument-Cluster **`hyprlock`** & QML Lockscreen Presets | — | ✅ |
| **Waybar**, **Strata**, **GTK 3/4**, **Starship**, **Mako** & **Vencord** | — | ✅ |
| Custom **`fastfetch`** Emblem & ASCII **Screensaver** | — | ✅ |
| Unified Non-Destructive **Theme-Switch Hook Suite** | — | ✅ |

---

## Color Palette

Inspired by the **Pagani Zonda Cinque** (1 of 5) and **Omarchy 5.0**: zero muddy grey haze, OLED-ready **Obsidian Carbon** surfaces, **WCAG AAA Warm Pearl White** typography, **Brushed Titanium** secondary metadata, and surgical **Rosso Cinque** focus accents.

| Role | Name | Hex | Contrast on `#0B0B0D` |
| :--- | :--- | :---: | :---: |
| Primary Background (`color0`) | **Obsidian Carbon** | `#0B0B0D` | — |
| Deep Surface | **Deep Exposed Carbon** | `#09090B` | — |
| Raised Surface / Chrome | **Matte Carbon** | `#141418` | — |
| Selection & Borders (`color8`) | **Dark Graphite** | `#2A2C32` | `13.2:1` *(sel text)* |
| Primary Foreground (`color7`) | **Warm Pearl White** | `#F2F0EC` | `16.7:1` (**AAA**) |
| Bright Foreground (`color15`) | **Pure Pearl** | `#FAF9F6` | `18.0:1` (**AAA**) |
| Muted / Metadata | **Brushed Titanium** | `#8E9299` | `5.8:1` (**AA**) |
| Primary Accent (`color1`) | **Rosso Cinque** | `#E11D2E` | `4.2:1` (**AA UI**) |
| Deep Racing Accent | **Deep Rosso Cinque** | `#D90429` | `3.8:1` (**UI**) |
| Bright Red (`color9`) | **Corsa Brake Glow** | `#FF4D5E` | `6.1:1` (**AA**) |
| Green (`color2`) | **Track Green** | `#5EA878` | `6.7:1` (**AA+**) |
| Yellow (`color3`) | **Pagani Brass** | `#D4A84F` | `8.7:1` (**AAA**) |
| Blue (`color4`) | **Machined Alloy** | `#7A8EA8` | `5.7:1` (**AA**) |
| Cyan (`color6`) | **Heat-Tint Cyan** | `#6EAAB5` | `7.5:1` (**AAA**) |
| Magenta (`color5`) | **Carbon Berry** | `#C25D73` | `4.9:1` (**AA**) |

Omarchy automatically generates matching themes for Ghostty, Alacritty, Foot, Kitty, Neovim, Helix, VS Code, Qt, Obsidian, and RGB keyboards straight from [`colors.toml`](colors.toml), alongside the included [`shell.toml`](shell.toml), [`btop.theme`](btop.theme), and [`chromium.theme`](chromium.theme).

---

## Included Wallpapers

Six clean, halo-free 4K/5K WebP plates curated from the full 20-plate collection:

1. `backgrounds/01-cinque-hero.webp` — Overhead Carbon Spine (`5120×2880`)
2. `backgrounds/02-cinque-cutout.webp` — See-Through `OMARCHY` Carbon Cutout (`5120×2880`)
3. `backgrounds/03-cinque-sunset.webp` — Italian Courtyard Sunset (`5120×2880`, halo-free)
4. `backgrounds/04-cinque-afterhours.webp` — Italian Courtyard Afterhours (`5120×2880`, halo-free)
5. `backgrounds/05-cinque-special-edition-neon.webp` — Special Edition 01: Neon Glitz (`3840×2160`)
6. `backgrounds/06-cinque-special-edition-nightscape.webp` — Special Edition 02: Nightscape (`5120×3200`)

---

## License

Theme configuration files and documentation are released under the **MIT License** (see [`LICENSE`](LICENSE)). Source automotive photography retains the rights of its respective photographers and Pagani Automobili.

---

<div align="center">

**[Upgrade to the Full Omarchy Cinque Suite](https://github.com/techaeris/omarchy-theme-cinque)** &nbsp;·&nbsp; **[Explore All Techaeris Omarchy Themes](https://techaeris.com/omarchy-themes-github/)**

</div>
