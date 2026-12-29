# Palette Extractor

Extract a color palette from a photo, entirely in your browser — nothing is uploaded.

**Live:** https://sabertoothlyon.github.io/palette-extractor/

## Features

- Upload a photo (tap **Photo**, drag & drop, or paste) or start from four built-in sample gradients: Sunset Coast, Koʻolau Greens, Reef, Desert Dusk
- Median-cut seeding + k-means refinement in plain JavaScript, 4–12 colors
- Sort by share of image, luminance, or hue
- Tap any swatch to copy its hex; each swatch shows RGB, HSL, and its share of the image
- Harmony suggestions from the selected color: complementary, analogous, triadic, split-complementary
- WCAG contrast checker: every palette pair, best first, with AA / AAA badges
- Exports, copy or download:
  - CSS custom properties (`--palette-1…`, plus `--bg / --surface / --text / --accent`)
  - Generic theme JSON (`name`, `colors`, derived `bg / surface / text / accent` roles)
  - Tailwind config snippet (`theme.extend.colors.palette`)
  - PNG palette strip (1200×630) with hex labels

Single `index.html`, no dependencies, portrait-friendly with a compact bottom control bar.
