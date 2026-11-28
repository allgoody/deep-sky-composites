# Bubble Nebula (NGC 7635) — our Hubble colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `hubble-3-filters-mosaic.png` here is reduced to 7,680 × 7,288 px. The full-size image (7,840 × 7,440 px) is the release file `bubble-nebula-hubble-3-filters-mosaic-full.png`.
- **Filter layers (hubble):** release file `bubble-nebula-hubble-layers.zip` (254 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One master, built from public Hubble exposures. It is a mosaic of 4 pointings (a 2 × 2 pattern), joined by `../../tools/mosaic_bubble.py` (the Little Dumbbell's method in [../little-dumbbell/MOSAICS.md](../little-dumbbell/MOSAICS.md), extended to 3 exposures per visit), and coloured by `../../tools/combine_bubble.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27 and 28. Pilot 2 of the star-forming nebulae: `../../tests/star-forming/README.md`. Master approved by the user on 2026-11-28.

## `hubble-3-filters-mosaic.png`

- **Size:** 7,840 × 7,440 px, 0.0396″/px (5.18′ × 4.91′). The frame of the published image: north 33.6° left of vertical.
- **File:** 101.4 MB, over `publish.py`'s 95 MB line. Publishing puts a copy reduced to 7,680 px in the public repository and the full file in a release.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 14471 (PI Zolt Levay), observed 2016-02-24 to 2016-02-29. Four visits (01 to 04), each with 3 exposures per filter. Drizzled visit files from MAST: `hst_14471_<visit>_wfc3_uvis_<filter>_id3b<visit>_drc.fits`, 12 files, 5.25 GB. Programme, PI and dates were read from MAST and the file headers on 2026-11-27.
- **Filters and colours:**

| Filter | Light | Exposure per visit | Display colour |
|---|---|---|---|
| F502N | oxygen, [O III] 500.7 nm | 1,950 s | blue |
| F656N | hydrogen, H-α 656.3 nm | 1,500 s | yellow-green |
| F658N | nitrogen, [N II] 658.3 nm | 3,600 s | red |

  Stars are a separate white layer: no starlight filter was taken, as for the Butterfly.

- **Made with:**
  1. `python -I tools/fetch_bubble.py objects/bubble-nebula/hubble/src-images` (15 min)
  2. `python -I tools/mosaic_bubble.py objects/bubble-nebula/hubble/src-images objects/bubble-nebula/hubble/out` (11 min, 5.6 GB): registration on stars, zero level per exposure and detector quarter, cosmic rays between visits, feathered joins. Writes `out/mosaic-<filter>.fits`.
  3. `python -I tools/combine_bubble.py objects/bubble-nebula/hubble/src-images objects/bubble-nebula/hubble/out --layers` (11 to 13 min, 10 to 13 GB; `--reuse` 5.5 min)
- **Layers:** `hubble/out/layers/`: one 16-bit grey PNG per filter, the white star layer, and `layers.json` (colour and level of each, saturation and local contrast). The JSON names the master by its build name, `bubble-hubble-ours.png`, which is byte-identical.
- **What this object needed beyond the Butterfly's method:**
  - **Sky from the darkest 64-px blocks, not the corners:** the corners hold nebula. Taken from the corners, the faint right half of the shell is lost.
  - **Registration:** the four visits disagreed by up to 0.75 px, although their headers say they are fitted to Gaia.
  - **The central star (BD+60 2522) saturates and bleeds** in every filter. The bleed bar (up to ±155 px along the rows), the rejected columns beside it (dark holes), and the saturated clumps within 80 px are emptied and filled from their surroundings. Inside 60 px, each filter is replaced by the star's own measured radial profile, blended into the data over 25 px; the core is kept as measured. This only removes the saturation's mark, like the saturated-star rebuild of `tests/broadband/`. Only stars whose saturated patch is at least 60 px wide get this; the fainter saturated star in the lower part of the bubble keeps its compact core.
- **Published image of the same data, for comparison:** ESA/Hubble `heic1608a` (7,857 × 7,462 px, 5.19′ × 4.93′, north 33.6° left of vertical; credit NASA, ESA, Hubble Heritage Team; its page lists O III 502 nm, H-α 657 nm and N II 658 nm). Every run writes `hubble/out/compare-ours-left-published-right.jpg`, `detail-*.jpg` and `pushin-1.5x-*.jpg`.
- **Matches:** the shell all round, the pillar with its knots, the clouds at the upper left and their yellow-olive colour, and the faint glow over the whole field, feature for feature.
- **Known defects:**
  - **The central star's diffraction spikes start about 60 px from the star** (inside, the rebuilt glow covers them), with a small bright dot where each spike begins. A very faint dashed line remains in the row to the star's left.
  - **The shadows are darker than in the published image,** and the faintest gas is olive where the published one is violet.
  - **The faint parts are grainier than in the published image,** which looks smoothed. It shows in a 1.5× push-in, not in the whole view.
  - **86% of the frame is covered by one visit,** so cosmic rays there rely on the archive's rejection across 3 exposures. No leftover hits were seen in the crops.
  - **No seam shows anywhere,** including where the four pointings meet (`hubble/out/crop-join-cross.jpg`).
- **On screen:** whole frame at 0.29 frame px per master px (height-limited). 1.5× push-ins hold.
- **Worth a camera move** (master pixels, x right, y down):
  - the central star and the pillar, about (3,900, 3,350);
  - the pillar's knots, about (4,400, 3,000);
  - the bright rim of the shell on the left, about (2,200, 4,000);
  - the clouds at the upper left, about (1,000, 1,100);
  - the far right edge of the shell, about (6,900, 4,100).

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 14471 (PI Z. Levay), from MAST/STScI. Processing: Mind Margins.`
- **Long:** "Based on observations made with the NASA/ESA Hubble Space Telescope, obtained from the Mikulski Archive for Space Telescopes at the Space Telescope Science Institute, which is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS5–26555. These observations are associated with program 14471. Colour composite and processing: Mind Margins."

## Not committed

`hubble/src-images/` (5.25 GB) and `hubble/out/`: the mosaics (`mosaic-*.fits`, 2.4 GB), the cache, the layers (243 MB), the comparison sheets and the logs of the twelve runs.
