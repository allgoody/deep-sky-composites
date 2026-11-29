# NGC 602 in the Small Magellanic Cloud — our Webb NIRCam colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `ngc-602-webb-layers.zip` (337 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Status: master approved by the user on 2026-11-29** (strength B of three). It is for chapter 6 of the star-forming nebulae video (`../astrophisics/long/03-star-forming-nebulae`). The master is 62 MB, under `publish.py`'s 95 MB line. The filter layers are in `webb/out/layers/` (5 filters, their blurred copies and `ngc602-webb-ours-layers.json`; they rebuild the master to within 0.003 of an 8-bit level on average; the JSON names the master by its build name, `ngc602-webb-ours.png`, which is byte-identical).

Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-29.

## `webb-nircam-5-filters.png`

- **Size:** 11,082 × 5,605 px, 0.0312″/px (5.76′ × 2.91′). Orientation: north 7.9° right of vertical, east left, as in the published image (its page: 8.7°). The frame is the rectangle every filter covers. It is wider than the published image (4.43′ × 2.90′): the extra 1.3′ on the right (west) is empty sky with background galaxies.
- **Data:** James Webb Space Telescope, NIRCam, programme 2662 (PI Peter Zeidler), "NGC 602 in the SMC, as seen by Webb", observation 1, 2023-04-25 (09:16 to 12:52 UT). Level-3 mosaics (`i2d`) from MAST, pipeline 3.0.0 (`jwst_1584.pmap`): `jw02662-o001_t001_nircam_clear-f115w_i2d.fits`, `..._clear-f150w_...`, `..._clear-f277w_...`, `..._clear-f335m_...`, `..._clear-f480m_...`. Both NIRCam modules, 24 exposures per filter (96 detector inputs short wave, 24 long wave), 1,288 s per filter. Read from the file headers on 2026-11-29; the product names are those listed by MAST in `research/download-manifest.md`.
- **Filters and colours:**

| Filter | Light | Display colour | Published colour |
|---|---|---|---|
| F115W | 1.15 µm: starlight; ionised gas and light scattered by dust | blue (medium stretch: stars, bright gas) | blue |
| F150W | 1.50 µm: starlight, scattered light | azure (soft stretch: the glow of the cavity) | blue |
| F277W | 2.77 µm: starlight, warm dust | green (hard stretch) | green |
| F335M | 3.35 µm: PAH, carbon molecules on dust grains: the ridges | orange (soft stretch) | yellow |
| F480M | 4.80 µm: warm dust | red (hard stretch: colour on the ridges only) | red |

  **Left out**, of the programme's 8 filters: F140M (inside F150W's band, the same picture, noisier), F210M (medium filter, noisy, and the worst detector rectangles of all), F356W (wide; PAH and continuum mixed, between F277W and F335M, it would blur the colour difference between the ridges and the starlight). Five filters show the gas glow, the dust ridges and the stars' colours (blue hot cluster stars, orange background galaxies and young dusty stars).

- **Made with:**
  1. Files from the bulk download (`tools/bulk_fetch.py`): the 8 `i2d` (12.0 GB) and the `crf` inputs of the four short-wave filters (44 GB; only used for the test below).
  2. `python -I tools/combine_ngc602.py objects/ngc-602/webb/src-images objects/ngc-602/webb/out --bin 1 --layers --name ngc602-webb-ours`. Stage 1 takes 14 min (peak 4.6–6.3 GB); `--reuse` skips it and the colour stage takes 3.7 min (5.2 GB). `--bin 4` makes a quarter-size preview in 2.5 min (15 s with `--reuse`). The strengths: `NG_LOCAL_CONTRAST=0.35 NG_SAT=1.4` (A), the defaults (B), `NG_LOCAL_CONTRAST=0.9 NG_SAT=1.8` (C).
  3. `python -I objects/ngc-602/tools/compare.py <master> objects/ngc-602/webb/src-images/weic2425a-published.jpg <dir>` writes crops beside the published image and 3840×2160 frames; `objects/ngc-602/tools/strengths.py` the A/B/C sheets with clipping and grain numbers.
- **Sky level:** each filter's darkest 64-px blocks are its black (as on the Cosmic Cliffs), then a black point of 7 × the noise for F115W and F150W, 2 × for the others.

### Instrument cleaning: what this object needed

The NGC 602 field is mostly faint gas and empty sky, so NIRCam's detector artefacts show far more than over the bright Cosmic Cliffs. In order of effect:

| Defect | Fix | Result |
|---|---|---|
| Rectangles in the sky level of the short-wave mosaics (detector and amplifier offsets of single exposures), worst in F140M and F210M | `flatten` (from `combine_webb.py`): the floor under everything (10th percentile over 7 × 32 px blocks, at most 0.06 MJy/sr) is taken away where the clean F277W shows empty sky; plus the higher black point | gone from the empty sky; a trace at the far edges |
| `tools/match_webb_bg.py` (the workshop's step fix) | tried on F115W: 96 inputs, both modules, 8.7 min, about 15 GB | **no gain:** block-scale unevenness 0.0120 → 0.0121 MJy/sr. Not used |
| One level per detector exposure, fitted from the mosaic's context map (`CON`) | tried (`NG_LEVELS=1`, in the script, off) | **worse:** levels of 0.12 MJy/sr rms, ten times the steps, took in nebula |
| Row bands (1/f read noise) | `destripe` on all five filters; for the long-wave filters also on the mosaic's own grid before the reprojection, since their rows lie 0.46° off the frame's | long-wave row bands in the cavity 4 × lower (F335M 0.0034 → 0.0009, F480M 0.0051 → 0.0013 MJy/sr) |
| A step between the two long-wave detectors (modules A and B), along a vertical line through the right ridge | measured on empty sky either side within 1,200 px of the edge and taken out of module A's share: F480M 0.036, F335M 0.011, F277W 0.008 MJy/sr | mostly gone |
| Bands and blocks of F115W inside the cavity's glow, where `flatten` cannot act | F115W given a medium stretch; F150W, cleaner, carries the soft blue glow | faint |
| Saturated star cores | `sat_cores` and `fill_from_rim` from `combine_tarantula.py`: 33 to 46 cores per filter, 63 to 127 holes filled | round stars, no dark centres |

- **Published image of the same data, for comparison:** ESA/Webb [`weic2425a`](https://esawebb.org/images/weic2425a/), "NGC 602 (NIRCam and MIRI image)", released 2024-10-23, 8,588 × 5,617 px, credit ESA/Webb, NASA & CSA, P. Zeidler, E. Sabbi, A. Nota, M. Zamani (ESA/Webb). It lists all 8 NIRCam filters plus MIRI at 10 µm (silicate), which our data set does not have. It is not the Chandra composite. Read 2026-11-29.
- **Matches:** the ridges, the pillars, the cluster, the galaxies and the stars, feature for feature (correlation 0.69 after scaling and a 0.8° turn; crops in `webb/out/cmp-sB/`).
- **Differs:**
  - Theirs: red ridges around a blue and pink cavity (the pink is most likely the MIRI layer and their own colours per filter). Ours: orange ridges around a mauve-brown cavity, with a black sky. The cavity glows in all our filters about equally, so in wavelength order it comes out mauve, not blue.
  - Ours is sharper at full size and has more contrast; theirs is smoother in the faint gas.
- **Known defects:**
  - Fine horizontal read-noise bands in the cavity's glow: faint, visible at 1.5× if you look for them (`webb/out/cmp-sB/frame-cluster-1.50.png`, lower left).
  - Grain in the cavity and on the dark side of the ridges at full size (8-bit grain 5.0 in the cavity; A has 4.2, C 5.9).
  - Clipped whites: 0.35% of pixels, almost all star cores, the diffraction-spike centres and the large galaxy's centre. The bright tip of the main pillar is near white.
  - A faint trace of the detector rectangles at the far edges of the frame, and of the module step along the right ridge in red.
  - Faint reddish rings round some stars on the empty sky (F480M star image).
- **On screen:** whole frame at 0.35 frame px per master px. Push-ins up to 1.5× hold (`webb/out/cmp-sB/frame-*-1.50.png`); the cavity bands are the limit.
- **Worth a camera move** (master pixels, x right, y down):
  - the cluster NGC 602 itself, about (3,140, 2,770): resolved to its centre;
  - the bright pillar tip lit by the cluster, about (2,215, 2,950);
  - the upper-left pillar, about (2,720, 1,340);
  - the right ridge, about (4,985, 2,030);
  - the bottom ridge, about (3,045, 4,340);
  - the far-right knot of dust and young stars, about (6,460, 3,415);
  - the large background galaxy, about (6,275, 2,630), and the bright star with six spikes, about (6,785, 4,245).

## Credit line

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 2662 (PI Peter Zeidler), from MAST/STScI. Processing: Mind Margins.`

Programme and PI were read from the file headers (`PROGRAM`, `PI_NAME`) on 2026-11-29.

## Not committed

`webb/src-images/` (12.0 GB of `i2d`, 44 GB of `crf`) and `webb/out/`: the caches (`cache-b1/`, `cache-b4/`), the step-fix test (`matched/`, 2.6 GB), the previews, the three strengths, the crops and frames, and the layers.
