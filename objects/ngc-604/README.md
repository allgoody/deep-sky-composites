# NGC 604 in the Triangulum Galaxy (M33) — our Webb NIRCam colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `ngc-604-webb-layers.zip` (154 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Status: master approved by the user on 2026-11-29** (strength "A" of three shown: the softest local contrast). Built for the star-forming nebulae video (`../astrophisics/long/03-star-forming-nebulae`, chapter 5). The filter layers are in `webb/out/layers/` (6 filters, their blurred copies, the range-compression map and `ngc604-webb-ours-layers.json`; the JSON names the master by its build name, `ngc604-webb-ours.png`, which is byte-identical).

Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-29.

## `webb-nircam-6-filters.png`

- **Size:** 4,248 × 4,326 px, 0.0312″/px (2.21′ × 2.25′), 24.1 MB. Orientation: the detector frame, north 65.3° right of vertical, as the published image (its page: 65.3°).
- **Data:** James Webb Space Telescope, NIRCam, programme 6555 (PI Macarena Garcia Marin), "Star-formation in a nearby galaxy", observation 1, target "Star_formation_region_A", observed 2024-01-28 20:55 UT to 2024-01-29 00:07 UT. Level-3 mosaics (`i2d`) from MAST, pipeline 3.0.0 (`jwst_1584.pmap`): `jw06555-o001_t001_nircam_clear-f090w_i2d.fits`, `..._clear-f187n_...`, `..._clear-f200w_...`, `..._clear-f335m_...`, `..._clear-f444w_...`, `jw06555-o001_t001_nircam_f444w-f470n_i2d.fits`. 5 dithers with both modules: 40 detector exposures per short-wave filter, 10 per long-wave filter; 2,362 s per filter (4,724 s for F187N and F470N). Read from the file headers on 2026-11-29.
- **Frame:** the mosaics hold both NIRCam modules side by side. NGC 604 fills one; the other is field of M33. The master is the module holding the nebula, cut to the rectangle every filter covers. It contains the whole published frame (ours is taller).
- **Filters and colours:**

| Filter | Light | Display colour | Published colour |
|---|---|---|---|
| F090W | 0.90 µm: starlight, ionised gas | blue | blue |
| F187N | 1.87 µm: Paschen-α, ionised hydrogen | azure (soft stretch: the glow inside the cavities) | cyan |
| F200W | 2.00 µm: starlight, hot dust | green (hard stretch: stars and bright rims) | green |
| F335M | 3.35 µm: PAH, carbon molecules on dust grains | cream-yellow (hard stretch: the bright PAH ridges) | yellow |
| F444W | 4.44 µm: warm dust | orange-red (soft stretch: the body of the gas) | red |
| F470N | 4.70 µm: molecular hydrogen (H₂) and warm dust | red | red |

- **Made with:**
  1. the files from the bulk download (`tools/bulk_fetch.py`, 5.4 GB of `i2d`; the 13 GB of short-wave `crf` exposures in `webb/src-images/crf-*` were fetched for `match_webb_bg.py`, which was tried and not used, see below)
  2. `python -I tools/combine_ngc604.py objects/ngc-604/webb/src-images objects/ngc-604/webb/out --bin 1 --layers --name ngc604-webb-ours`. Stage 1 takes 7 min and the colour stage 13 min, peak memory 2.8 GB; `--reuse` skips stage 1. `--bin 4` makes a quarter-size preview in 1.5 min (12 s with `--reuse`). `N6_<SETTING>=` overrides a setting for tuning (for example `N6_LOCAL_CONTRAST=0.6 N6_SKY_FLOOR=1.8`, strength "B").
  3. `python -I objects/ngc-604/tools/compare.py objects/ngc-604/webb-nircam-6-filters.png objects/ngc-604/webb/src-images/weic2407a-published.jpg objects/ngc-604/webb/out/compare --layers objects/ngc-604/webb/out/layers` writes crops beside the published image, the 3840×2160 frames, and the three colour-moment layers on their own.
- **Sky level:** each filter's darkest 64-px blocks (0.5th percentile) are its black, as on the Cosmic Cliffs: the field is M33's disc, crowded with stars and faint gas, with no truly empty sky.
- **Cleaning (instrument only):**
  - 1/f read-noise bands: removed along the rows, on the mosaic grid for the short-wave filters and on each long-wave mosaic's own grid (its rows run exactly along the detector rows).
  - An amplifier step in F470N: the sky is 0.018 to 0.028 MJy/sr lower over the first ~520 columns of the module (one detector amplifier is 512 columns), which the soft stretch made into a dark strip in the H₂ layer. Levelled per row band (`amp_step`). F335M and F444W have none.
  - Saturated star cores filled ring by ring from the rim (from the Tarantula script).
  - Star wings: in F187N and the long-wave filters, a star's compact light outside its F200W footprint is cut to 15 to 30 %. The wider long-wave PSF otherwise gave every field star an orange halo, and F187N's noisy wings broke into azure specks round the bright stars.
  - Six one-filter blobs (two in F335M, two in F187N, a cosmic-ray streak in F200W, one in F470N) filled from their surroundings (`BLOB_CLEAN`, positions in the script).
- **Range compression** (from the Tarantula): only darkens, radius 40 px, threshold 0.6; it touches 4.4 % of the frame (the cluster and the bright rims), so the core is resolved instead of white.
- **Tried, not used:** `tools/match_webb_bg.py` (the detector-step fix) on F187N. In this crowded field it changed the background roughness by nothing measurable (0.058 against 0.059 MJy/sr), and its correction grew each round. It is the first try on a two-module mosaic.
- **Published image of the same data, for comparison:** ESA/Webb `weic2407a`, "NGC 604 (NIRCam image)" (credit NASA, ESA, CSA, STScI), 4,159 × 3,374 px, 2.16′ × 1.76′, released 2024-03-09.
- **Matches:** the bubbles and cavities, the central cluster, the filaments of the rims, the two holes above the centre, the bright star with spikes at the left, feature for feature at full resolution (`webb/out/compare/crops-*.jpg`).
- **Differs:**
  - Ours has stronger contrast and darker cavities; the published image has a softer white glow over the centre and carries faint red over more of the field.
  - Field stars come out warmer and larger than in the published image (peach-white against its small white-yellow stars). Most of them are red giants of M33, bright at 3 to 4.5 µm; cutting their long-wave light further turned the faint ones cyan.
  - The colours follow wavelength order as theirs nearly do; F335M is cream-yellow here, so the PAH ridges read paler.
- **Known defects:**
  - The brightest star (lower left, about (245, 3,572)) keeps a few small blue specks beside its core; visible at 1.5× if you look for it.
  - The H₂ layer (F470N) is the grainiest of the three colour-moment layers at 1.5×. A faint step of about 0.015 MJy/sr is left in its lowest rows near x 1,000, below the noise.
  - About 1.0 % of pixels are clipped white, almost all of them star cores and spikes.
- **On screen:** whole frame at 0.50 frame px per master px (height-limited). Push-ins up to 1.5× hold well (`webb/out/compare/frame-cluster-1.50.png`, `frame-holes-above-1.50.png`).
- **Worth a camera move** (master pixels, x right, y down):
  - the central cluster inside the main cavity, about (2,610, 2,250);
  - the two holes above the centre, about (2,350, 1,240) and (2,810, 1,230);
  - the large dark cavity on the right, about (3,100, 1,830);
  - the bright white rim below the cluster, about (2,480, 2,480);
  - the bright star with eight spikes, upper left, about (615, 1,175);
  - an elongated orange background galaxy above the nebula, about (2,220, 670), and two compact glowing knots above it at about (2,075, 330) and (2,090, 490).

## The colour moment (chapter 5): Paschen-α, then PAH, then H₂

The three layers `ngc604-webb-ours-f187n.png`, `-f335m.png` and `-f470n.png` each look clean on their own (`webb/out/compare/frame-layer-*.png`). They are 16-bit grey; value = pixel / 65535 × 3.0 (the JSON's `white`). Shown alone, scale by about 1/1.3: their 99.9th percentiles are 1.27 (Pa-α), 1.83 (PAH) and 1.31 (H₂), so the PAH layer may need a little more headroom on its brightest ridges.

- **Pa-α (F187N):** fine filaments over the whole nebula, the cavities' rims sharpest.
- **PAH (F335M):** the bright ridges round the cavities, black inside them.
- **H₂ (F470N):** a softer, wider glow following the same rims; the grainiest of the three.

Layer × colour × level, summed, then the steps in the JSON (local contrast from the blur files, saturation lowered where the range compression worked, soft shoulder) rebuild the master to within 0.005 % on average (largest difference 2 of 255).

## Credit line

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 6555 (PI Macarena Garcia Marin), from MAST/STScI. Processing: Mind Margins.`

Programme and PI were read from the file headers on 2026-11-29.

## Not committed

`webb/src-images/` (5.4 GB of `i2d`, 13.2 GB of `crf`, the published JPG) and `webb/out/`: the caches (`cache-b1/`, `cache-b2/`, `cache-b4/`), the strength variants A, B and C, the review sheets, the crops and frames, and the layers (148 MB).
