# Photo Frames Repository — Antigravity Handoff Guide

## Overview
This repository bundle contains **43 photo frame template assets** (37 AI-generated templates + 6 user-edited preferred versions) across **6 style series** and **7 aspect ratios** (`1:4`, `9:16`, `3:4`, `4:5`, `1:1`, `3:2`, `16:9`).

All photo cutouts are **pure solid white (`#FFFFFF`)** rectangular regions, ready for automatic slot detection (bounding-box extraction via contour/thresholding) or `multiply` blend-mode compositing.

## Directory Structure
- `frames/01_classic_vintage/` — 7 classic retro/photobooth templates + 2 user-edited clean versions
- `frames/02_velvet/` — 6 plush velvet-textured templates (black, espresso, burgundy, emerald, plum, navy)
- `frames/03_korean_film_staggered/` — 6 Korean distressed film templates with staggered/asymmetric layouts
- `frames/04_color_block_film/` — 6 color-blocked distressed film templates + 1 user-edited cocoa/mint polka-dot version
- `frames/05_manicure_inspired/` — 6 lotus-pink & ocean-turquoise manicure-inspired templates (3 tonal + 3 contrast) + 2 user-edited clean versions
- `frames/06_amber_tortoiseshell/` — 6 amber tortoiseshell & milky blush-pink manicure-inspired templates + 1 user-edited 1+4 five-cut version
- `manifest.json` — Machine-readable index with exact pixel dimensions, aspect ratios, slot counts, and `is_user_edited` / `superseded_by` flags.

## User Aesthetic Preferences (for Next Steps)
1. **Preferred Versions**: When `superseded_by` is non-null in `manifest.json`, prefer the `*_edited.jpg` variant as the default active template (the user prefers minimal/clean accents and customized layouts on those 6 templates).
2. **Core Taste**: Matte Korean vintage film grain, tasteful color-blocking (solid + contrasting thin borders, polka dots, or two-tone splits), translucent amber tortoiseshell / milky blush-pink palettes, staggered/asymmetric grids, and minimal single-accent typography.
3. **Suggested Antigravity Next Steps**:
   - Build a web-based photo frame composer / studio reading directly from `manifest.json`.
   - Auto-detect white cutout bounding boxes (`RGB > 248`) to support drag-and-drop photo placement, zoom/pan, and high-res PNG/JPG export.
