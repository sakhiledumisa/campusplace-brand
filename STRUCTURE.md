# CampusPlace Brand Assets Structure

Official CampusPlace brand assets organized for easy access.

## Directory Structure

### `/new/` - Designer Source (read-only)
Original exports of the new black/white brand. **Do not edit**; everything in `/logo/` is derived from here.

### `/logo/` - Source Marks & Lockups
Copies of the source SVGs from `/new/`.

- `campusplace-mark-solid-light.svg` / `campusplace-mark-solid-dark.svg` - Solid mark
- `campusplace-mark-inset-light.svg` / `campusplace-mark-inset-dark.svg` - Inset (bezel) mark
- `campusplace-logo-solid-light.svg` / `campusplace-logo-solid-dark.svg` - Horizontal lockup, solid mark
- `campusplace-logo-inset-light.svg` / `campusplace-logo-inset-dark.svg` - Horizontal lockup, inset mark

### `/logo/svg-masters/` - Raster-Ready SVG Masters
Normalized masters: integer `width`/`height` matching the `viewBox`, no `<text>`/`<image>`, IDs unique per file.

**Transparent-corner brand marks** (rounded square fills 100% of the viewBox):
- `campusplace-mark-solid-{light|dark}-{32|64}.svg` - Single compound path (glyph knocked out of squircle)
- `campusplace-mark-inset-{light|dark}-{512|1024}.svg` - Inset mark with filters/gradients

**Full-bleed opaque icons** (no transparent corners; OS applies its own mask):
- `apple-touch-icon-180.svg` - Inset-light mark in 144×144 safe zone at (18, 18)
- `icon-1024.svg` - Expo / App Store icon, inset-light mark in 820×820 safe zone at (102, 102)

**Android adaptive & PWA maskable:**
- `adaptive-icon-1024.svg` - Transparent; white glyph only in 676×676 box at (174, 174). Pair with `#0A0A0A` background
- `icon-maskable-512.svg` - `#0A0A0A` full-bleed; white glyph in 410×410 safe zone at (51, 51)

**Social:**
- `og-image-1200x630.svg` - `#0A0A0A` background, inset-dark lockup centered (≥120px padding)

### `/bimi/` - Email Authentication
- `bimi.svg` - SVG Tiny PS format, 512×512px, <32KB

---

## Naming Convention

```
campusplace-{mark|logo}-{solid|inset}-{light|dark}[-{size}].svg
{platform-icon}-{size}.svg
```

---

## Brand Color

Monochrome: **#0A0A0A** (black) and **#D8D8D8** (off-white).

## Typography

- **Wordmark:** Outfit Bold (700), outlined to paths, lockup only
- **Headings:** Space Grotesk
- **Body & UI:** Fira Sans

---

**Last Updated:** December 06, 2026
