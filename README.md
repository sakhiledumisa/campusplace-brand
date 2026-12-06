# CampusPlace Brand Assets

Official brand assets repository for CampusPlace. Includes logos, icons, and BIMI authentication files.

🔗 **Live Gallery:** [View all assets](https://static.campusplace.org/)

## 📁 Repository Structure

```
campusplace-brand/
├── logo/              → Source marks & lockups (8 SVGs)
│   └── svg-masters/   → Normalized, raster-ready SVG masters (13 files)
├── bimi/              → Email authentication (1 file)
├── og/                → Open Graph images (reserved)
├── index.html         → Interactive brand assets gallery
├── STRUCTURE.md       → Detailed structure documentation
└── LOGO-SPECS.md      → Logo specifications and requirements
```

## 🎨 What's Included

### Brand Logos

- **Source marks & lockups (`logo/`):** solid and inset marks + horizontal lockups, light and dark
- **SVG masters (`logo/svg-masters/`):** 32/64 solid marks, 512/1024 inset marks, full-bleed app & touch icons, Android adaptive foreground, PWA maskable icon, 1200×630 OG image

### BIMI Logo (1 file)

- **Email Authentication:** SVG Tiny PS compliant logo for BIMI
- Format: 512×512px, <32KB, solid background

## 🚀 Usage

### Download Assets

Visit the [live gallery](https://static.campusplace.org/) to:

- 📥 Download individual assets
- 🔗 Copy direct links
- 👁️ Preview all logos

### Direct URLs

All assets are publicly accessible via GitHub Pages:

```
https://static.campusplace.org/logo/campusplace-logo-solid-light.svg
https://static.campusplace.org/logo/svg-masters/campusplace-mark-solid-dark-32.svg
https://static.campusplace.org/bimi/bimi.svg
```

## 🎯 Brand Guidelines

### Brand Colors

Monochrome black / white.

- **Black (Primary):** #0A0A0A (RGB 10, 10, 10). Light-mode marks, icon & OG backgrounds
- **Off-White:** #D8D8D8 (RGB 216, 216, 216). Dark-mode marks, glyph on dark backgrounds, BIMI background
- **Inset dark surface:** #262626 (lockup) / #22262F (mark)

### Typography

- **Brand wordmark:** Outfit Bold (700), reserved for the Campus Place lockup, always outlined to paths in SVG
- **Headings (h1–h6, display & card titles):** Space Grotesk
- **Body & UI (paragraphs, posts, buttons, inputs, metadata):** Fira Sans

Tokens: `--font-heading` / `--font-display` → `"Space Grotesk", sans-serif`; `--font-sans` / `--font-body` → `"Fira Sans", sans-serif`; `--font-brand` → `"Outfit", sans-serif`.

### Logo Usage

- **Web favicon:** `svg-masters/campusplace-mark-solid-{light|dark}-32.svg`
- **Primary branding:** `logo/campusplace-logo-{solid|inset}-{light|dark}.svg`
- **iOS:** `svg-masters/apple-touch-icon-180.svg` (export to PNG)
- **Expo / App Store:** `svg-masters/icon-1024.svg`
- **Android adaptive:** `svg-masters/adaptive-icon-1024.svg` on `#0A0A0A` background
- **PWA maskable:** `svg-masters/icon-maskable-512.svg`
- **Social preview:** `svg-masters/og-image-1200x630.svg` (export to PNG)
- **Email authentication:** Use `bimi/bimi.svg` for BIMI setup

## 📄 Documentation

- **[STRUCTURE.md](STRUCTURE.md)** - Complete file structure and naming conventions
- **[LOGO-SPECS.md](LOGO-SPECS.md)** - Logo specifications and requirements

## ✨ Features

### Interactive Gallery

- 🌑 Dark, modern UI
- 📱 Fully responsive design
- 💾 One-click downloads
- 🔗 Copy direct links
- ✓ Visual feedback on copy
- 👁️ Preview in new tab

## 🛠️ Technical Details

### BIMI Logo Requirements

- Format: SVG Tiny PS (version 1.2, baseProfile="tiny-ps")
- Dimensions: 512×512px square
- Size: <32KB
- Background: Solid (no transparency)
- No clipPath, gradients, or opacity

### File Naming Convention

```
{name}-{size}.{ext}
```

Examples:

- `campusplace-mark-solid-light-32.svg`
- `icon-maskable-512.svg`
- `og-image-1200x630.svg`

## 📝 Notes

- ✅ All files are optimized for web delivery
- ✅ Complete coverage for web, mobile, and PWA usage
- ✅ BIMI-compliant email authentication logo
- ⚠️ This repository contains **public brand assets only**

## 📜 License

© 2026 CampusPlace. All rights reserved.

These brand assets are proprietary to CampusPlace and may not be used without permission.

**Last Updated:** December 06, 2026
