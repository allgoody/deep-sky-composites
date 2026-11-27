# Southern Crab Nebula (Hen 2-104): our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `southern-crab-hubble-layers.zip` (8 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public Hubble exposures with `../../tools/combine_southern_crab.py` (workflow: `../../README.md`; mixed narrow and wide filters as on NGC 2899, `../ngc-2899/MIXED-FILTERS.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. The user approved the look on 2026-11-27 (the version that shows the legs, with the central star's diffraction spikes kept).

For the research sheet, not for the image: the Southern Crab is the nebula of a symbiotic star pair, not a true planetary nebula.

To use it in an episode, copy the PNG (and the layers, if the image is built on screen) into the episode's `src-images/`, and put the details below into the research sheet and `description.md`.

## `hubble-6-filters.png`

- **Size:** 2080×2440 px, 0.03962"/px (82" × 97"). 2.2 MB.
- **Orientation:** the same as the published image: north 16.3° left of straight up.
- **Frame:** the published frame (centre RA 14h 11m 52.22s, Dec −51° 26′ 28.92″), 10 px smaller on each side. That is the largest frame in this orientation that all six filters cover; it holds the whole nebula, including the two far blobs.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 15677 "Spectroscopy and Imaging of the Southern Crab Nebula" (PI Max Mutchler).
  - Visit 01, 11 March 2019: F475W, F502N, F656N. Visit 02, 13 March 2019: F606W, F658N, F673N. The two visits are at different roll angles, on slightly different grids.
  - HAP visit-level drizzled files from MAST, `hst_15677_<visit>_wfc3_uvis_<filter>_idyh<visit>_drc.fits`, 349 MB each, 2.09 GB in all.
  - Programme, PI, title, dates and exposures read from MAST and the file headers on 2026-11-27.
- **Filters and colours:**

| Filter | Exposure | Light | Used for | Display colour (RGB) | Level |
|---|---|---|---|---|---|
| F475W | 30 s, 1 exposure | wide blue-green band (g) | stars only | blue of the star layer | |
| F502N | 3750 s, 7 exposures | oxygen, [O III] 500.7 nm | the gas | azure (0.00, 0.55, 1.00) | 0.95 |
| F606W | 20 s, 1 exposure | wide visible band (V) | stars only | red of the star layer | |
| F656N | 3100 s, 7 exposures | hydrogen, H-alpha 656.3 nm | the gas | yellow-orange (1.00, 0.80, 0.18) | 0.50 |
| F658N | 3100 s, 7 exposures | nitrogen, [N II] 658.3 nm | the gas | orange (1.00, 0.45, 0.05) | 0.40 |
| F673N | 3750 s, 7 exposures | sulphur, [S II] 671.6 and 673.1 nm | the gas | red (1.00, 0.18, 0.06) | 0.30 |

  The gas is the sum of the four narrow filters. The stars are a separate layer: their light in F475W (blue) and F606W (red), green the mean of the two, in physical units (`PHOTFLAM`), scaled so that a 5,800 K blackbody is white.

- **Made with** (from `composites-lab`; the first run takes about 3 minutes, `--reuse` under 1 minute):

```
python -I objects/southern-crab/tools/fetch.py objects/southern-crab/hubble/src-images
python -I tools/combine_southern_crab.py objects/southern-crab/hubble/src-images objects/southern-crab/hubble/out --layers
```

  The result is `hubble/out/southern-crab-hubble.png`; this master is a copy of it.

- **Published image of the same data, for comparison:** ESA/Hubble `heic1907a` ("The Crab of the Southern Sky", Hubble's 29th anniversary image, 18 April 2019), 2100×2460 px, 1.39′ × 1.62′. Its page lists four filters, [O III], H-alpha, [N II] and [S II]; the wide filters are not listed. Every run writes `hubble/out/compare-ours-left-published-right.jpg` and full-resolution crops `detail-*.jpg` (ours | published, same frame, pixel for pixel).
- **How it compares:**
  - The structure matches feature for feature: the inner hourglass and its rings, the two arms, the lobes of knots, the two far blobs, and the star field.
  - Ours shows the legs (the faint streaks that run out from the centre through the lobes) more continuously than the published image. This was asked for.
  - Our knots are a little more orange, where the published ones are yellow. Our sky is black, where the published one is dark grey.

### How it was made

What is new compared with NGC 2899:

- **One frame for two visits:** every filter is reprojected once (bicubic) onto the published frame, as on the Butterfly. The visits agree to better than 0.1 px (measured on 127 stars).
- **Saturated core:**
  - The central star saturates in F502N, F656N and both wide filters. Its charge bleeds about 100 px along the detector column, which is tilted in this frame.
  - Pixels where one exposure passed 55,000 electrons are marked, grown by 3 px, and filled from their surroundings (normalised Gaussian, growing until filled) before resampling. That is instrument cleaning; nothing is painted, and the core shows as a white star.
  - F658N and F673N do not saturate there.
- **Bright gas taken for star light:** F606W contains H-alpha and [N II], so the bright rings next to the star counted as star light and the core blew out to white. On bright nebula (above 30 × noise in F658N), star discs are kept at 14 px.
- **Range compression,** as on the Butterfly: the brightness is divided by a copy blurred over 60 px, after the filters are stretched without a cap at 1.2. This brings out the rings of the inner hourglass.
- **Single wide exposures:**
  - The archive cannot reject cosmic rays with one exposure, and the chip gap is empty. Hits are found by comparing filters.
  - The chip gap is not treated as an edge; stars in it are taken from the narrow filters and shown white. The gap crosses only empty sky at the lower right.
  - Two hits sometimes fall on the same spot in both wide exposures and pass as a "star". A star must also show in the narrow filters, at least a quarter as strongly as its wide-filter brightness predicts. This dropped 202 such fakes.
- **Star colours:**
  - The visits' roll angles differ, so a bright star's spikes point two ways, blue from F475W and red from F606W. A bright star takes one colour, measured over 40 px, and its faint glow keeps only 40% of that colour.
  - The halo of a bright star shows only in the deep narrow filters, where it came out red from [S II]. On empty sky, a smoothed copy of that glow is taken out of the narrow filters (the telescope's glow).
- **The legs:** their light is 0.3 to 1.3 × the per-pixel noise.
  - The black point of the faint light is 0.3 × noise with a soft toe (`LEG_FLOOR`, `LEG_TOE`). The faintest light, below 1 × noise, is blurred 6 px (`LEG_SMOOTH`).
  - Knots are blurred only below 2 × noise and by 2.5 px (`FAINT_SMOOTH`, `FAINT_FULL`), so they stay crisp.
  - With the NGC 2899 settings (black point 1.2 × noise, 5 px blur below 5 × noise) only the knots showed.

## Layers for the video: `hubble/out/layers/` (not committed)

- Each narrow filter as a 16-bit grey PNG on the master's pixel grid, in display orientation: `southern-crab-hubble-<filter>.png`. The star layer is three files, `southern-crab-hubble-stars-r.png`, `-g.png` and `-b.png`.
- The range compression and local contrast are already in the filter layers. `southern-crab-hubble-layers.json` gives each layer's colour, level and scale.
- To rebuild the master:
  1. Sum layer × colour × level over the four filters.
  2. Apply saturation 1.3.
  3. Add the star layer.
  4. Apply the soft shoulder.

  This rebuilds the master to within 1 level in 255.
- To show one gas alone, show its layer in its colour.

## Features worth a camera move

Pixel positions in the master, (x, y) from the top left. Still frames: `python -I objects/southern-crab/tools/frames.py objects/southern-crab/hubble-6-filters.png objects/southern-crab/hubble/out/frames`.

| Feature | Position | Note |
|---|---|---|
| Whole nebula with both far blobs | (1040, 1200) | about 1,950 px wide and 2,150 px tall; held at 0.9 to 1.0 frame px per master px |
| Inner hourglass: two bright rings around the central star, the white core with its spikes | (1049, 1099) | the strongest push-in; 1.5× holds, 2.0× only briefly |
| Left arm: smooth orange arc ending in a blue [O III] tip | (541, 1098) | |
| Right arm: bright knotted rim, blue at its outer end | (1498, 1122) | |
| Upper lobe: legs and knots streaming upward | (978, 659) | the legs read best on a slow drift |
| Lower lobe: long legs of knots, bright left rim | (1144, 1513) | |
| Far blob, upper right: orange knots and blue wisps | (1706, 390) | 82% across the frame; a push-in here runs out of image on the right at 1.5× |
| Far blob, lower left | (374, 1757) | a star with red cross-shaped spikes sits above it at (275, 1666) |
| Brightest field star, blue-white with spikes | (886, 2216) | |

**Largest size on screen:** hold at up to 1.0 frame pixel per master pixel; push in to 1.5. At 2.0 it is soft and grainy, so only briefly at the end of a move. The object is about 2,150 px tall, so in a 3840×2160 frame the whole nebula fills the height at 1.0.

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 15677 (PI M. Mutchler), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA, and STScI", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27. The wording follows `research/data-terms.md` in the workshop.

## Known defects and differences

- **Diffraction spikes of the central star:** long, thin yellow-blue lines across both lobes, from the narrow filters of visit 01. They are in the data and were kept by choice. They show in a slow zoom across the lobes.
- **Grain** in the legs and the faint outer gas, about as in the published image. It shows from about 1.5 frame pixels per master pixel.
- **Bright blue star at (886, 2216):** a larger and bluer halo than in the published image, and faint red spikes in a second direction (the second visit).
- **Star at (275, 1666):** its core saturated in F475W only; faint red cross-shaped spikes from the narrow filters.
- **Knot colour:** more orange than the published yellow. H-alpha made yellower turned the inner rings green, so this is a compromise within one colour per filter.
- **Stars in the chip gap** of the wide filters (a band across empty sky at the lower right) are white: their colour cannot be measured there.
- **Interpolation:** the image was resampled once (bicubic) to turn it into the published orientation.

No frame edge, seam or step shows in the 4K frames.

## Other files

- `tools/survey.py` lists the programme in MAST, `tools/fetch.py` downloads the six files and the published JPG (`--sizes` lists them first), `tools/frames.py` makes the 4K stills.
- `hubble/src-images/` (2.09 GB) and `hubble/out/` (the comparisons, the trial versions `round-*.png`, the layers and the cache) are ignored by git.
