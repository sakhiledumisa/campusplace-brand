# CampusPlace Logo Specifications

## Source Files (`logo/`)

| File | viewBox | Notes |
|---|---|---|
| `campusplace-mark-solid-light.svg` | 40×48 | `#0A0A0A` solid mark |
| `campusplace-mark-solid-dark.svg` | 40×48 | `#D8D8D8` solid mark |
| `campusplace-mark-inset-light.svg` | 48×48 | `#0A0A0A` inset mark |
| `campusplace-mark-inset-dark.svg` | 48×48 | `#171717` inset mark |
| `campusplace-logo-solid-{light,dark}.svg` | 221×48 | Solid mark + wordmark |
| `campusplace-logo-inset-{light,dark}.svg` | 234×54 | Inset mark + wordmark |

## SVG Masters (`logo/svg-masters/`)

| File | Size | Background | Safe zone |
|---|---|---|---|
| `campusplace-mark-solid-light-32.svg` | 32×32 | Transparent corners | Full viewBox |
| `campusplace-mark-solid-light-64.svg` | 64×64 | Transparent corners | Full viewBox |
| `campusplace-mark-solid-dark-32.svg` | 32×32 | Transparent corners | Full viewBox |
| `campusplace-mark-solid-dark-64.svg` | 64×64 | Transparent corners | Full viewBox |
| `campusplace-mark-inset-light-512.svg` | 512×512 | Transparent corners | Full viewBox |
| `campusplace-mark-inset-light-1024.svg` | 1024×1024 | Transparent corners | Full viewBox |
| `campusplace-mark-inset-dark-512.svg` | 512×512 | Transparent corners | Full viewBox |
| `campusplace-mark-inset-dark-1024.svg` | 1024×1024 | Transparent corners | Full viewBox |
| `apple-touch-icon-180.svg` | 180×180 | Full-bleed `#0A0A0A` | 144×144 @ (18, 18) |
| `icon-1024.svg` | 1024×1024 | Full-bleed `#0A0A0A` | 820×820 @ (102, 102) |
| `adaptive-icon-1024.svg` | 1024×1024 | Transparent (pair with `#0A0A0A`) | 676×676 @ (174, 174) |
| `icon-maskable-512.svg` | 512×512 | Full-bleed `#0A0A0A` | 410×410 @ (51, 51) |
| `og-image-1200x630.svg` | 1200×630 | Full-bleed `#0A0A0A` | ≥120px padding |

### Rules
- Explicit integer `width`/`height` equal to the `viewBox`
- No `<text>` or `<image>` elements; the wordmark is outlined **Outfit Bold** paths
- `<defs>` IDs are unique per file (prefixed `cp-<file>-…`)

## Raster Exports (to generate from masters)
- `favicon.ico` (16/32/48) ← `campusplace-mark-solid-*-32.svg`
- `apple-touch-icon.png` (180) ← `apple-touch-icon-180.svg`
- `icon.png` (1024, Expo) ← `icon-1024.svg`
- `adaptive-icon.png` (1024, Expo) ← `adaptive-icon-1024.svg`
- `icon-maskable-512.png` ← `icon-maskable-512.svg`
- `og-image.png` (1200×630) ← `og-image-1200x630.svg`

## Brand Color
- **Black:** #0A0A0A
- **Off-White:** #D8D8D8

## Typography
- **Wordmark:** Outfit Bold (700), lockup only
- **Headings:** Space Grotesk
- **Body & UI:** Fira Sans
