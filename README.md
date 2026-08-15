# wfc grid

A 2D procedural pattern generator built on **wave function collapse** (the overlapping model).
It samples every possible n×n window from a tiny seed image, figures out which windows can sit
next to each other, and stitches them into an endless, seamless texture — a new one every run.

Made for **Hack Club Greeble** (2D procedural pattern generator → printed on stuff).

## Try it

Open `index.html` in any browser. No build step, no dependencies, no frameworks — one file.

- **R** — new pattern (or the regenerate button)
- **E** — export a PNG (up to 4096px, ready for printing)
- 🎲 — random seed

## Parameters (6 configurable)

| param | what it does |
|---|---|
| seed | any number (hex) — same seed + same settings = same pattern |
| grid | 16×16 up to 64×64, how detailed the generated texture is |
| pattern size | 2×2 or 3×3 windows sampled from the seed image |
| seed image | world map · circuit board · caves · zigzag |
| palette | default · dusk · candy |
| export size | 1024 / 2048 / 4096 px PNG |

## How it works

1. **Sample** — every n×n window of the seed image (with wrapping) becomes a "pattern"; each
   gets a weight equal to how often it appears.
2. **Constrain** — two patterns may touch only if their overlapping strip matches exactly.
3. **Collapse** — pick the lowest-entropy cell, choose a pattern weighted by frequency,
   propagate the constraint to neighbours. On a dead end, backtrack and try another pattern.
4. **Stitch** — each collapsed cell draws its pattern into the output, overlapping cells share
   pixels, so the whole texture is seamless and tileable forever.

## Greeble requirements

- [x] 100% code-generated (no images, no assets — the seed images are strings in the source)
- [x] indefinite size — tileable output, export up to 4096px
- [x] outputs a 2D image (PNG export)
- [x] 4+ configurable parameters (6)
