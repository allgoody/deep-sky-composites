# Pillars of Creation (M16, the Eagle Nebula): our Webb and Hubble colour composites

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `hubble-3-filters-mosaic.png` here is reduced to 6,700 × 6,934 px. The full-size image (6,860 × 7,100 px) is the release file `pillars-of-creation-hubble-3-filters-mosaic-full.png`.
- `webb-nircam-6-filters.png` here is reduced to 4,404 × 7,680 px. The full-size image (7,998 × 13,948 px) is the release file `pillars-of-creation-webb-nircam-6-filters-full.png`.
- **Filter layers (hubble):** release file `pillars-of-creation-hubble-layers.zip` (251 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.
- **Filter layers (webb):** release file `pillars-of-creation-webb-layers.zip` (922 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Status: both looks approved by the user on 2026-11-28 ("Medium for both").** Made for the star-forming nebulae video, so it can dissolve from Hubble's view to Webb's. Both masters are over `publish.py`'s 95 MB line. Publishing puts a copy reduced to 7,680 px on the long side in the public repository and the full file in a release; the Hubble copy is reduced further, to 6,700 px, because its 6,860 × 7,100 px version (108.3 MB) is over GitHub's 100 MiB per-file limit. The filter layers are in `webb/out/layers/` and `hubble/out/layers/`. Their JSON files name the masters by their build names (`pillars-webb-ours.png`, `pillars-hubble-ours.png`), which are byte-identical to the masters.

Each filter has one display colour, in wavelength order. All colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27 and 28.

The two masters are not on the same frame. The Hubble one is on Hubble's published frame (north 35° left of vertical, wider than tall). The Webb one is on Webb's published orientation (north 1.8° right of vertical, tall). To dissolve between them, the video has to rotate and scale one onto the other. A star match is the way to do that; this folder does not do it.

## `webb-nircam-6-filters.png`

- **Size:** 7,998 × 13,948 px (portrait), 0.0312″/px (4.16′ × 7.25′).
- **Orientation:** north 1.8° right of vertical. The published image's page gives 2.6°.
  - The pipeline mosaic lies on its side (PA_APER 91.83°, north towards +x).
  - The script flips it vertically and turns it 90° anticlockwise. Both are exact pixel moves; nothing is resampled.
- **Data:** James Webb Space Telescope, NIRCam, programme 2739 (PI Klaus M. Pontoppidan), "JWST Cycle 1 Outreach Campaign", observation 1.
  - Observed on 2022-08-14 and on 2022-09-02.
  - Level-3 mosaics (`i2d`) from MAST, pipeline 3.0.0 (`jwst_1584.pmap`):
    - `jw02739-o001_t001_nircam_clear-f090w_i2d.fits`
    - `..._clear-f187n_...`, `..._clear-f200w_...`, `..._clear-f335m_...`, `..._clear-f444w_...`
    - `jw02739-o001_t001_nircam_f444w-f470n_i2d.fits`
  - Saved locally as `nircam_<filter>_i2d.fits` (18.6 GB in all).
  - Effective exposure: 3,221 s per filter, 5,798 s for F187N and F470N.
  - Read from MAST and the file headers on 2026-11-28.
- **Filters and colours:**

| Filter | Light | Display colour | Published colour (weic2216b) |
|---|---|---|---|
| F090W | 0.90 µm: starlight, light scattered by dust, ionised gas | blue | purple |
| F187N | 1.87 µm: Paschen-α, ionised hydrogen | azure | blue |
| F200W | 2.00 µm: starlight, hot dust | green | cyan |
| F335M | 3.35 µm: PAH, carbon molecules on dust grains | cream-yellow | yellow |
| F444W | 4.44 µm: warm dust | orange | orange |
| F470N | 4.70 µm: molecular hydrogen and warm dust | red | red |

- **Made with:**
  1. `python -I tools/fetch_ranged.py objects/pillars-of-creation/webb/src-images nircam_<filter>_i2d.fits=mast:JWST/product/jw02739-o001_t001_nircam_<pupil>-<filter>_i2d.fits ...` (6 files, 18.6 GB; log in `webb/fetch.log`)
  2. `python -I tools/combine_pillars_webb.py objects/pillars-of-creation/webb/src-images objects/pillars-of-creation/webb/out --bin 1 --layers`. Stage 1 writes `cache-b1/` (3.5 GB). With `--reuse`, the colour stage alone took 740 s, peak memory 8.0 GB. `--bin 4` makes a quarter-size preview.
  3. `python -I objects/pillars-of-creation/tools/compare.py webb objects/pillars-of-creation/webb/out/pillars-webb-ours.png objects/pillars-of-creation/webb/src-images/weic2216b-published.jpg objects/pillars-of-creation/webb/out/compare` writes crops beside the published image and the 3840×2160 frames.
- **Sky level:** each filter's darkest 64-px blocks are its black. There is plain sky at the top of the frame.
- **Range compression (new for this object):** the big pillar's tip blew out to flat white in the colour sum.
  - Where the 100-px blur of the image is above 0.6, the image is divided by 1 + (blur − 0.6). That is 2.4% of the frame; the strongest factor is 0.67.
  - The layers have the same factor applied, so they add up to the master. Their JSON says so: `"range_compression": "already in the layers"`.
- **Not done:** the detector-step fix (`match_webb_bg.py`). No step shows at full size or in a 1.5× push-in. A faint horizontal line in the top sky is in the published image too.
- **Published image of the same data, for comparison:** ESA/Webb `weic2216b`, 8,423 × 14,589 px (credit NASA, ESA, CSA, STScI; J. DePasquale, A. Koekemoer, A. Pagan (STScI)).
- **Matches:** the three pillars, the red molecular-hydrogen jets at the pillar edges, the stars and the haze around them, feature for feature at full resolution (`webb/out/compare/crops-*.jpg`).
- **Differs:**
  - The colours are in wavelength order, as in theirs. Overall ours is a little cooler in the haze and warmer in the stars.
  - The big pillar's tip is cream-white where the published image is gold-yellow. That comes from the range compression and the F335M cream.
  - The lower-left pillar tip is orange-brown where theirs is red-yellow. The F470N red knots are there but less red.
- **Known defects:**
  - Stars are warmer (more orange) than in the published image.
  - The range compression flattens the brightest part of the big pillar's tip a little. It keeps its structure at full size.
- **On screen:** the master is tall. On a 16:9 screen the whole frame shows at 0.155 frame px per master px (height-limited), or the width fills the screen with a vertical pan. Push-ins up to 1.5× hold well (`webb/out/compare/frame-*-1.50.jpg`).
- **Worth a camera move** (master pixels, x right, y down):
  - the big pillar's tip, about (6,000, 2,930);
  - the middle pillar's tip, about (6,880, 4,740);
  - the "finger" on the right pillar, about (6,640, 6,420);
  - the lower-left pillar tip and its jets, about (2,080, 10,320).

## `hubble-3-filters-mosaic.png`

- **Size:** 6,860 × 7,100 px, 0.0396″/px (4.53′ × 4.69′).
- **File:** 108.3 MB, over `publish.py`'s 95 MB line and over GitHub's 100 MiB per-file limit. Publishing puts a copy reduced to 6,700 × 6,934 px (98.6 MB) in the public repository and the full file in a release.
- **Orientation:** the published image's frame, north 35.0° left of vertical. Centre RA 18ʰ18ᵐ52.72ˢ, Dec −13°50′21.97″.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 13926 (PI Zolt Levay), target LBN67-UVIS.
  - Visits 05–10, observed 2014-09-02 to 2014-09-05.
  - 18 visit-level `drc` files from MAST: `hst_13926_<05-10>_wfc3_uvis_<f502n|f657n|f673n>_ick9<visit>_drc.fits` (8.84 GB).
  - Exposure per visit: F502N 3,000 s (visits 05–08) or 2,000 s (09–10); F657N 1,800 or 1,200 s; F673N 2,700 or 1,800 s.
  - Read from MAST on 2026-11-28.
- **Filters and colours:**

| Filter | Light | Display colour |
|---|---|---|
| F502N | 502 nm: [O III], doubly ionised oxygen | blue |
| F657N | 657 nm: H-α with [N II], ionised hydrogen | yellow-green |
| F673N | 673 nm: [S II], ionised sulphur | red |

The published image's page lists the same three filters but gives no colours.

- **Made with:**
  1. `python -I tools/mosaic_pillars.py objects/pillars-of-creation/hubble/src-images objects/pillars-of-creation/hubble/out` puts the six visits on the published frame.
     - Each visit is registered on stars: offsets up to 30 mas, 1.8 mas left after the fit.
     - Zero levels are fitted per exposure and amplifier quarter.
     - Cosmic rays are rejected between visits.
     - The joins are feathered.
     - Writes `mosaic-<filter>.fits`; log in `hubble/out/mosaic.log`.
  2. `python -I tools/combine_pillars_hubble.py objects/pillars-of-creation/hubble/src-images objects/pillars-of-creation/hubble/out --layers`. Full size takes about 35 min; stage 1 needs about 10–13 GB, so start it only with 16 GB free. `--bin 2` makes a half-size preview; `--reuse` skips stage 1.
  3. `python -I objects/pillars-of-creation/tools/compare.py hubble objects/pillars-of-creation/hubble/out/pillars-hubble-ours.png objects/pillars-of-creation/hubble/src-images/heic1501a-published.jpg objects/pillars-of-creation/hubble/out/compare`
- **Sky level:** each filter's darkest 64-px blocks.
- **Repairs (new for this object):**
  - **Reflection ghost:** WFC3 leaves an elongated reflection of the bright star at the upper left, in all three filters. It is filled as an ellipse of 910 × 420 px centred at master (825, 692), tilted 47°. That is 60 px wider all round than the visible oval, so the ghost's dark fringe goes too, with a 60 px blend into the data.
    - Inside it, the sky is a smooth surface that meets the surroundings all round.
    - On that surface goes sky texture copied from beside the ghost, 460 px away on either side, with stars left out. It is scaled to the scatter of the sky around the ghost.
    - What is there is made up; no real structure under the ghost survives. The dust lanes that cross the area stop at its edge and pick up again on the other side.
  - **Saturated stars:** the bleed cleanup works in 61 × 61 px squares. The mosaic grid is turned against the detector, so the 31 × 901 px column bands of the Bubble script emptied stripes across the frame.
  - **Bleed columns:** gaps along a row up to 40 px are filled from both sides, plus noise of the local grain.
  - **Detector bad columns:** where one exposure misses a column, what is left sits 1–2σ low over hundreds of rows. Two such lines crossed the middle pillar.
    - An offset no wider than 6 px that holds over about 320 rows and stands above the local noise is taken off.
    - Then pixels far below their row neighbours in those columns get the row median.
    - In this run: 20 columns and 317 pixels in F502N, 36 and 1,254 in F657N, 56 and 1,563 in F673N. A faint trace of the right-hand line across the middle pillar may still show at full size.
- **Published image of the same data, for comparison:** ESA/Hubble `heic1501a`, 6,780 × 7,071 px (credit NASA, ESA/Hubble and the Hubble Heritage Team).
- **Matches:** the three pillars, the evaporating globules at their tips, the jet in the middle pillar's tip, the small globule at the lower right and the stars, feature for feature at full resolution (`hubble/out/compare/crops-*.jpg`).
- **Differs:**
  - The sky is blue where theirs is teal and dusky red.
  - The pillars are rust-brown with dark cores where theirs are red-brown. Ours has more contrast, as the user asked.
  - The bright rims are cream-white, where theirs are yellow-green.
  - The top right is darker in ours.
- **Known defects:**
  - Grain: the narrow-band data is faint, so the sky and the pillar bodies are grainy at full size, most in the lower left.
  - The ghost area at the upper left is made up (see Repairs). At screen scale it does not show. At full size it is a slightly smoother patch where the dust lanes fade out.
  - The stars are white with short spikes, where theirs are orange.
- **On screen:** whole frame at 0.304 frame px per master px (height-limited). Push-ins up to 1.5× hold, with grain showing in the faint sky (`hubble/out/compare/frame-*-1.50.jpg`).
- **Worth a camera move** (master pixels, x right, y down):
  - the left pillar's tip, about (2,540, 1,200);
  - the middle pillar's tip with its jet, about (3,980, 2,200);
  - the right pillar's tip, about (4,800, 3,270);
  - the pillars' base, about (3,090, 6,040);
  - the small globule at the lower right, about (6,100, 6,530).

## Credit lines

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 2739 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.`

`Data: NASA/ESA Hubble Space Telescope, programme 13926 (PI Zolt Levay), from MAST/STScI. Processing: Mind Margins.`

Programmes and PIs were read from MAST and the file headers on 2026-11-28.

## Not committed

`webb/src-images/` (18.6 GB) and `hubble/src-images/` (8.84 GB), and everything under `webb/out/` and `hubble/out/`:
- the caches (`cache-b1/`, 3.5 GB; `cache.npz`);
- the Hubble mosaics;
- the previews and the crops and frames;
- the layers (879 MB for Webb, 240 MB for Hubble).

`review/` holds the strength sheets the user chose from.
