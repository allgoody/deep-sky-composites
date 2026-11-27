# Helix Nebula (NGC 7293) — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `helix-webb-layers.zip` (664 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public archive exposures with `../../tools/combine_helix.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-28. Approved by the user on 2026-11-28 (approved as is, with the F187N seam listed under Known defects).

To use it in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## Which part of the nebula this is

**Not the whole Helix: one section of its ring.** The frame is 5.79 × 4.19 arcmin; the Helix is about 25 arcmin across. Its centre lies 3.9 arcmin south-west of the central star (position angle 238°). The central star is outside the frame, about 3,400 px above the top edge (in the direction of the top, slightly right of centre). So the picture runs outward from about 1.8 to 6 arcmin from the star, across the inner edge of the ring on its south-west side:
- top: the inner cavity, nearly empty, with background galaxies and the first isolated knots;
- middle and bottom: thousands of the ring's cometary knots, their heads towards the star (up), their tails pointing away (down).

For a whole-nebula view the video needs another image (the survey names the 2-filter Hubble ACS mosaic, programme 9700).

## `webb-nircam-6-filters.png`

- **Size:** 11124×8056 px, 77 MB, at 0.03122″/px. That is the native scale of the NIRCam short-wavelength mosaics; the long-wavelength filters (0.063″/px) were reprojected onto it, bicubic. Under 95 MB, so `tools/publish.py` keeps it in git at full size.
- **Frame and orientation:** the field of the published image weic2601a (its page: 5.81×4.21 arcmin, north 63.6° right of vertical), on the short-wavelength mosaic's own pixel grid (north 63.8° right of vertical). Image matching gives our pixel = published pixel to within a 0.03 % scale difference (ECC 0.98, `webb/out/pub-align.json`).
- **Data:** James Webb Space Telescope, NIRCam, programme 6557 (PI Macarena Garcia Marin, "Imaging dust knots in a planetary nebula"), observation 1, target "PN_edge", observed 2024-10-24. Read from MAST and the file headers on 2026-11-27. Level-3 mosaics (`i2d`, MJy/sr) from MAST:
  - `jw06557-o001_t001_nircam_clear-f115w_i2d.fits`
  - `jw06557-o001_t001_nircam_clear-f187n_i2d.fits`
  - `jw06557-o001_t001_nircam_clear-f212n_i2d.fits`
  - `jw06557-o001_t001_nircam_clear-f356w_i2d.fits`
  - `jw06557-o001_t001_nircam_clear-f444w_i2d.fits`
  - `jw06557-o001_t001_nircam_f444w-f470n_i2d.fits`

  Together 12.59 GB. Exposure times from the headers: F115W and F444W 1611 s each, the other four 3973 s each. For the sky matching of F115W, its 80 level-2.5 exposures (`crf`, 9.4 GB) were also used.
- **Filters and colours** (the published page gives two filters each blue, green and red; ours gives each its own colour):

| Filter | Light | Display colour |
|---|---|---|
| F115W | wide band, 1.15 µm | blue |
| F187N | hydrogen, Paschen-alpha, 1.87 µm | blue-cyan |
| F212N | molecular hydrogen, 2.12 µm | green |
| F356W | wide band, 3.56 µm | yellow |
| F444W | wide band, 4.44 µm | orange |
| F470N | molecular hydrogen, 4.70 µm | red |

- **Made with:**
  ```
  python -I tools/fetch_helix.py objects/helix/webb/src-images
  python -I tools/fetch_helix_crf.py objects/helix/webb/src-images/nircam_f115w_i2d.fits objects/helix/webb/src-images/crf-f115w
  python -I tools/match_webb_bg.py objects/helix/webb/src-images/nircam_f115w_i2d.fits objects/helix/webb/src-images/crf-f115w objects/helix/webb/src-images/matched/nircam_f115w_i2d.fits
  python -I tools/combine_helix.py objects/helix/webb/src-images objects/helix/webb/out --matched objects/helix/webb/src-images/matched --layers
  ```
  `--matched` takes the corrected F115W only; F187N stays the archive mosaic (see Known defects), so the matched F187N is kept apart, in `src-images/matched-not-used/`.
  Run times and memory (this PC, 2026-11-28):
  - downloads: mosaics about 1.5 h, crf about 1 h;
  - `match_webb_bg.py`: about 7.5 min and **19.6 GB** peak per filter;
  - stage 1: about 9 min, peak 3 GB;
  - full run from the cache (`--reuse --layers`): 17.9 min, peak 5.7 GB;
  - `--reuse --preview`: about 70 s; `--reuse --crop x,y,w,h`: about 30 s.
- **Layers:** `webb/out/layers/` (ignored by git; the commands above make them again):
  - one 16-bit grey PNG per filter on the master's pixel grid (86 to 126 MB each);
  - a small blurred copy of each, for the local contrast step;
  - `helix-webb-ours-layers.json`, with the colours, levels and finishing steps.

  Checked with `tests/motion/tools/rebuild.py`: the rebuild is exact (no pixel off by more than 1 level of 255; 0.32 % off by 1), and the scene-style rebuild is never off by more than 3.
- **Published image of the same data, for comparison:** ESA/Webb `weic2601a`, "Helix Nebula (NIRCam image)", released 20 January 2026. Its credit line: "NASA, ESA, CSA, STScI, A. Pagan (STScI)".
- **How it compares:**
  - The structure matches knot for knot: the band of bright knots on the left, the cometary knots and their tails, the three bright stars with spikes and blue halos, the background galaxies.
  - Ours is a little more saturated gold-orange; the published image has a softer blue Paschen-alpha haze on the inner side of the band.
  - Our sky is black, where the published image lifts it to dark navy, so some of the faintest blue background galaxies are fainter.

## What the script does beyond the Southern Ring's

- **Memory:** nothing holds all six filters at once. Stage 1 writes each filter to its own cache file; the cleaning and stretching go one filter at a time and write to disk; the star cores and the colour sum read the stretched filters back through memory maps.
- **Frame:** the master is the published field cut out of the short-wavelength mosaic's own grid, so F212N is not resampled at all and F115W and F187N only by their sub-pixel offsets.
- **Hot pixels too bright for the speck test** (`remove_hot`): a patch above 20 × the filter's white point that no other filter shows. F470N had one of 11,300 MJy/sr (white point 18) inside the guard zone of a bright star's spikes.
- **Specks near the brightest stars:** inside the spike guard, a patch is still removed when no other filter is sharp there at all.
- **Star glow kept:** `remove_star_glow` is off. Subtracting the average ring profile left dark wedges between the spikes; the published image keeps the blue halo.
- **Fixed physical white points** per filter (MJy/sr), raised 1.3 to 1.9 times above the 99.8th percentiles so the bright band does not blow out white.

## Known defects

- **A straight seam in F187N (Paschen-alpha)**:
  - where: horizontal, at y about 6090, from x 0 to about 3300, across the bright band of knots on the left;
  - what: above it the band is paler, below it browner; it is the edge between two detector footprints (one detector of one exposure ends there), a level difference of about 0.2 MJy/sr in the archive mosaic;
  - visible at full size and in a push-in on that part of the band; at the whole-frame view it reads as a faint straight edge of the band;
  - not fixed. `match_webb_bg.py` made it larger (0.28 MJy/sr: the two detectors of that exposure moved in opposite directions), so F187N uses the archive mosaic. Two seam fits were tried and dropped: a ramp per edge (it left new rectangles at the ends of each segment) and one offset per exposure fitted on the mosaic's edges (`../../tools/helix_seams.py`; the gas dominated the measured jumps).
- **Faint vertical blocks in the empty sky at the top** (F187N): visible only when the image is brightened about 2 times.
- **The round blue halo of the brightest stars** has a fairly firm outer edge where it meets the black sky.

## Features worth a camera move

Pixel positions are in the master (x right, y down). Push-ins up to **1.5×** (2560×1440 master pixels to a 3840×2160 frame) are clean and sharp; see `webb/out/pushin-1.5x-*.jpg` (each with a `-published` twin). For the band of knots on the left, keep the end of a push-in above y 5600 or below y 6600, away from the seam.

| Feature | Centre (x, y) | Notes |
|---|---|---|
| Whole section | (5562, 4028) | hold at about 0.35× (11124 px to 3840) |
| Brightest star, with spikes and blue halo | (5870, 2190) | in front of the inner cavity; knots right below it; `pushin-1.5x-bright-star.jpg` |
| Isolated comet-like knots with long tails | (9500, 1400) | the clearest single knots, tails pointing away from the star; `pushin-1.5x-comet-tails-top-right.jpg` |
| Band of bright knots, inner ring edge | (2000, 5000) | the densest knots; `pushin-1.5x-knots-band-left.jpg`; seam below it at y about 6090 |
| Second bright star in the knots | (7700, 4230) | |
| Dense knots at the bottom edge | (6000, 7300) | `pushin-1.5x-ring-bottom.jpg` |
| Spiral background galaxy | (10560, 6110) | |

## Credit line

- **Short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 6557 (PI M. Garcia Marin), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA, CSA, STScI, A. Pagan (STScI)", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27 (PI listed there as "Garcia Marin, Macarena"). The wording follows `research/data-terms.md` in the workshop.

## Not committed

`webb/src-images/` (12.59 GB of mosaics, 18.8 GB of crf exposures, the matched F115W and F187N mosaics, the published JPG) and `webb/out/`, which holds:
- the working master;
- the layers;
- the comparisons: `compare-*.jpg`, `detail-*.jpg`, `pushin-*.jpg`, `seam-y6090-*.jpg`;
- the stage-1 cache, `cache/` (about 4.5 GB);
- the scratch diagnostics, starting with `_`.

The scripts download and rebuild all of it.
