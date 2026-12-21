# Aquatic Prism — UI Theme Plugin for Google Antigravity

[![Antigravity Theme](https://img.shields.io/badge/Antigravity-Theme%20Plugin-0A0F18?style=flat-square&logoColor=F1F5F9)](https://github.com/NightyVision/aquatic-prism-theme)
[![Mode: Dark](https://img.shields.io/badge/Mode-Dark-0A0F18?style=flat-square)](#palette--surface-tokens)
[![Wallpaper: 4K Lossless WebP](https://img.shields.io/badge/Wallpaper-3482%C3%972160%20Lossless%20WebP-6EE7C8?style=flat-square)](#wallpaper-engineering)
[![License: MIT](https://img.shields.io/badge/License-MIT-F1F5F9?style=flat-square)](LICENSE)

**Aquatic Prism** is a minimalist dark glassmorphism UI theme plugin for **Google Antigravity**, pairing pearl silver-white accents, translucent frosted surfaces, champagne-gold inline code, and sparing muted-ruby semantic highlights over a sharp, lossless 4K underwater wallpaper.

> 中文安装与使用说明请参阅 [使用说明.md](./使用说明.md) 或下方 [中文快速安装](#快速安装中文)。

---

## Preview

### Home View
![Aquatic Prism Home Preview](./docs/preview-home.jpg)

### Chat View
![Aquatic Prism Chat Preview](./docs/preview-chat.jpg)

---

## Highlights

- **High-Readability Dark Glassmorphism**: Tuned for both **Default** and **Strong** contrast modes — chat wallpaper opacity (`0.35` over `#0A0F18`) delivers **6.7:1+ contrast** for `#FFFFFF` prose even over the brightest areas of the artwork (exceeding WCAG AA `4.5:1`), while keeping Home at full brightness (`1.0`).
- **4K Lossless WebP Wallpaper (`<= 4 MiB` Compliant)**: Encoded as pixel-exact lossless WebP (`3482×2160`, `2.91 MiB`) matched to the main conversation pane's `1.61` aspect ratio so the artwork fills the pane cleanly without edge cropping or compression artifacts.
- **Balanced Syntax Highlighting**: Custom Prism token palette featuring pearl-white identifiers, soft mint strings (`#C6E6D8`), warm sand numbers (`#F3CCA0`), champagne-gold inline code (`#FDE68A`), and sparing muted-ruby keywords (`#E05A6D`).
- **Zero-Dependency & Cross-Platform**: Pure Antigravity theme plugin (`plugin.json` + JSONC theme + local WebP/SVG assets) that works identically on Windows, macOS, and Linux.

---

## Installation

Antigravity loads user theme plugins from `~/.gemini/config/plugins/<dir>/`.

### Option 1: Clone Directly (Recommended)

**Windows (PowerShell):**

```powershell
git clone https://github.com/NightyVision/aquatic-prism-theme.git "$env:USERPROFILE\.gemini\config\plugins\aquatic-prism"
```

**macOS / Linux:**

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/NightyVision/aquatic-prism-theme.git ~/.gemini/config/plugins/aquatic-prism
```

### Option 2: Download ZIP

1. Download the latest ZIP from **Code → Download ZIP** (or from **Releases**).
2. Extract the archive into your Antigravity global plugins directory and rename the folder to `aquatic-prism` so the layout matches:
   - **Windows**: `%USERPROFILE%\.gemini\config\plugins\aquatic-prism\plugin.json`
   - **macOS / Linux**: `~/.gemini/config/plugins/aquatic-prism/plugin.json`

### Activate the Theme

1. Open **Google Antigravity** (restart once if the plugin does not appear immediately).
2. Open **Plugins**, locate **Aquatic Prism**, and ensure it is enabled.
3. Click **Apply** on the **Aquatic Prism** theme card under **Themes**, or go to **Settings → Appearance → Preset** and select **Aquatic Prism**.
4. You can switch themes or revert to `Default` anytime under **Settings → Appearance → Preset**.

---

## 快速安装（中文）

**Windows（PowerShell）：**

```powershell
git clone https://github.com/NightyVision/aquatic-prism-theme.git "$env:USERPROFILE\.gemini\config\plugins\aquatic-prism"
```

**macOS / Linux：**

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/NightyVision/aquatic-prism-theme.git ~/.gemini/config/plugins/aquatic-prism
```

安装完成后打开 Antigravity（若未自动刷新请重启一次），在 **Plugins → Aquatic Prism → Themes** 点击 **Apply**，或在 **Settings → Appearance → Preset** 中选择 **Aquatic Prism** 即可生效。详细调优见 [使用说明.md](./使用说明.md)。

---

## Palette & Surface Tokens

All theme tokens live in [`themes/aquatic-prism.json`](./themes/aquatic-prism.json):

| Role | Token | Value | Notes |
| :--- | :--- | :--- | :--- |
| Base Background | `seeds.background` | `#0A0F18` | Deep abyssal navy backing |
| Primary Foreground | `seeds.foreground` | `#FFFFFF` | Maximum legibility over wallpaper & frosted cards |
| Primary Accent | `seeds.primary` / `primaryForeground` | `#F1F5F9` / `#0A0F18` | Pearl silver-white controls & active indicators |
| Inline Code | `seeds.codeForeground` | `#FDE68A` | Champagne gold for instant scanability |
| Sidebar Surface | `seeds.sidebar` / `sidebarStrong` | `#0A0F18B3` / `#0A0F18CC` | 70% (Default) / 80% (Strong) translucent glass |
| Cards & Composer | `seeds.card` / `cardStrong` | `#0A0F18D9` / `#0A0F18E6` | 85% (Default) / 90% (Strong) frosted containers |
| Borders & Glow | `seeds.border` / `cardBorder` / `homeGlow` | `#FFFFFF2E` / `#FFFFFF4D` / `#FFFFFF40` | Crisp translucent white hairlines |
| Status Accents | `success` / `warning` / `error` | `#6EE7C8` / `#F3CCA0` / `#E05A6D` | Mint, warm sand, and sparing muted ruby |
| Home Wallpaper | `wallpapers.home` | `opacity: 1.0` | Full brightness with Antigravity's native bottom fade |
| Chat Wallpaper | `wallpapers.chat` | `opacity: 0.35` | Calibrated for Default-contrast readability |

---

## Wallpaper Engineering & Customization

Edit [`themes/aquatic-prism.json`](./themes/aquatic-prism.json) and save — Antigravity automatically reloads theme changes:

- **Adjust Chat Brightness**: Change `wallpapers.chat.opacity` (default `0.35`; range `(0, 1]`). Increase toward `0.45–0.50` for a brighter wallpaper, or enable **Strong** contrast in Appearance settings for an additional `55%` dark veil.
- **Use Your Own Wallpaper**:
  - Supported raster formats: `.webp`, `.png`, `.jpg`, `.jpeg` — **must be `<= 4 MiB`** (files larger than 4 MiB are rejected by the theme loader).
  - For 4K artwork, lossless WebP typically fits comfortably under 4 MiB while preserving pixel-exact sharpness:
    ```bash
    python -c "from PIL import Image; Image.open('input.png').convert('RGB').save('assets/custom.webp', 'WEBP', lossless=True, quality=100, method=6)"
    ```
  - Update `wallpapers.home.src` and `wallpapers.chat.src` to point to your relative path inside `assets/`.

---

## Repository Structure

```text
aquatic-prism/
├── plugin.json                        # Antigravity plugin manifest
├── README.md                          # Documentation (EN / 中文)
├── 使用说明.md                         # Detailed Chinese usage & migration guide
├── LICENSE                            # MIT License
├── assets/
│   ├── logo.svg                       # Plugin icon
│   └── aquatic-prism-source.webp      # 3482×2160 lossless WebP wallpaper (2.91 MiB)
├── docs/
│   ├── preview-home.jpg               # Theme preview screenshot (Home view)
│   └── preview-chat.jpg               # Theme preview screenshot (Chat view)
└── themes/
    └── aquatic-prism.json             # Theme schema (JSONC)
```

---

## License

Theme configuration, JSONC schema, SVG icon, and documentation are released under the [MIT License](./LICENSE).
Please ensure you hold appropriate rights or attribution for any custom wallpaper artwork you distribute or substitute in `assets/`.
