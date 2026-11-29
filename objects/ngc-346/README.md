# NGC 346 in the Small Magellanic Cloud — our Webb NIRCam colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `webb-nircam-6-filters.png` here is reduced to 7,680 × 4,472 px. The full-size image (13,542 × 7,886 px) is the release file `ngc-346-webb-nircam-6-filters-full.png`.
- **Filter layers (webb):** release file `ngc-346-webb-layers.zip` (816 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Status: master approved by the user on 2026-11-29** (strength "A" of three shown: the softest local contrast). Built for the star-forming nebulae video (`../astrophisics/long/03-star-forming-nebulae`, chapter 6). The filter layers are in `webb/out/layers/`: 6 filters, their blurred copies, the range-compression map (`-tone.png`) and `ngc346-webb-ours-layers.json`. The JSON names the master by its build name, `ngc346-webb-ours.png`, which is byte-identical.

Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-29.

## `webb-nircam-6-filters.png`

- **Size:** 13,542 × 7,886 px, 0.0312″/px (7.04′ × 4.10′), 118 MB. Over 95 MB, so `tools/publish.py` will put a 7,680 px copy in git and the full size in the release assets.
- **Orientation:** landscape. It is the mosaic's own grid, flipped vertically: north points left (84.6° counter-clockwise from up) and east points down. The published image is portrait, with north 5.4° right of vertical.
- **Data:** James Webb Space Telescope, NIRCam, programme 1227 (PI Margaret Meixner), "NGC 346: Star Formation at Low Metallicity in the Small Magellanic Cloud", target NGC-346. Read from the file headers and MAST on 2026-11-29.
  - **Observation 2:** observed 2022-07-16, 08:34 to 10:31 UT. This is the main mosaic: `jw01227-o002_t005_nircam_clear-<filter>_i2d.fits`. It has 96 detector exposures per short-wave filter (8 detectors × 12 dithers) and 24 per long-wave filter. Effective exposure (header `EFFEXPTM`) is 515 s per filter.
  - **Observation 25:** observed 2022-07-16, 10:44 to 11:40 UT: `jw01227-o025_t005_...`. It covers the top-left corner and a notch that observation 2 misses, with 32 inputs. Its weight is about 6× higher (WHT ~520 against ~87). Effective exposure is 601 s.
  - Pipeline 3.0.0 (`jwst_1584.pmap`).
  - Observations 14, 17 and 26 are other pointings and were not used.
- **Frame:** the box that every filter covers, after adding observation 25 and filling the short-wave detector gaps (see Cleaning). With the published frame turned on its side, ours covers about the same height, and is about 1′ longer along the north–south axis (left to right).
- **Filters and colours:**

| Filter | Light | Display colour | Published colour |
|---|---|---|---|
| F115W | 1.15 µm: starlight, light scattered by dust | blue | not used |
| F187N | 1.87 µm: Paschen-α, ionised hydrogen | azure (firm stretch, black point 2.5σ, see Known defects) | not used |
| F200W | 2.00 µm: starlight, hot dust | green | blue |
| F277W | 2.77 µm: starlight, warm dust | yellow | cyan |
| F335M | 3.35 µm: PAH, carbon molecules on dust grains | orange | orange |
| F444W | 4.44 µm: warm dust | red | red |

- **Made with:**
  1. The files from the bulk download: `i2d` and the short-wave `crf` exposures in `webb/src-images/` and `webb/src-images/crf-<filter>/`, 76 GB.
  2. Sky matching of the short-wave mosaics (F115W, F187N, F200W) of both observations, run once per mosaic:

     `python -I objects/ngc-346/tools/match_webb_bg_lean.py <i2d> webb/src-images/crf-<filter> webb/out/matched/<obs>_<filter>_i2d.fits --report webb/out/matched/report`

     This is the method of `tools/match_webb_bg.py` (4 rounds, 201-row bands) with less memory: 11.2 GB peak for observation 2, where the original would need about 20 GB. Its output is byte-identical to the original's on observation 25 F115W. Each run takes 4 to 14 min.
  3. `python -I tools/combine_ngc346.py objects/ngc-346/webb/src-images objects/ngc-346/webb/out --bin 1 --matched objects/ngc-346/webb/out/matched --layers`
     - Stage 1 takes 60 min, and the colour stage takes 9 min (13 min with `--layers`). Peak memory is 7.1 GB (8.6 GB with layers).
     - `--reuse` skips stage 1. `--bin 4` makes a quarter-size preview.
     - `--frame full` shows the whole grid instead of the box, and `--region x0,y0,x1,y1` builds one window at full size.
     - `N3_<SETTING>=` overrides a setting for tuning. For example, strength "B" is `N3_LOCAL_CONTRAST=0.55 N3_SAT=1.45 N3_SKY_FLOOR=1.6 N3_SOFT_F444W=0.3`, and "C" is `0.75 / 1.55 / 2.0`, plus `N3_SOFT_F444W=0.4 N3_SOFT_F335M=0.7`.
  4. `python -I objects/ngc-346/tools/compare.py objects/ngc-346/webb-nircam-6-filters.png objects/ngc-346/webb/out/ngc346-webb-ours.json objects/ngc-346/webb/src-images/weic2301a-published.jpg <out-dir> --frames --places "name=x,y;..."` writes three things:
     - the whole frame beside the published image;
     - 1,200 px crops at full resolution;
     - 3840×2160 frames, both the whole frame and 1.5× at each place.

     It reprojects the published image onto our grid exactly, using the AVM astrometry in its JPG.
- **Sky level:** each filter's darkest 64-px blocks are its black, as on the Cosmic Cliffs. The pipeline's own level is not used.
- **Black point:** set from a local noise map in 64-px blocks, because observation 25 is much deeper than observation 2.
  - The look was tuned on `--bin 4` previews, and at full size the black point and cut follow that binning's noise: × 0.46 to 0.51 short-wave, × 0.79 to 0.88 long-wave.
  - Without this, the full-size image cut away the faint short-wave gas and turned orange (`TUNE_BIN`).
- **Cleaning (instrument only):**
  - **Detector-gap fill.** Observation 2's short-wave mosaics have zero-weight gaps about 150 px wide between the detectors: two vertical and one horizontal, 4.7 % of the grid. No archive product fills them. Inside the gaps only, each short-wave filter is filled by a local linear fit to F277W (a·F277W + b), so the strips carry long-wave structure scaled to the short-wave filter. The fill is a little softer, and star colours there are approximate.
  - **1/f read-noise bands:** removed along the rows in every filter, capped at 1.5 × each filter's noise.
  - **Joining observation 25:** a constant offset per filter, from the faint half of the overlap, then weighted by WHT and feathered over 150 px.
  - **F187N specks:** pixels sharp in F187N but not in F200W, on faint sky only, replaced by their 5-px median (0.1 % of pixels).
  - **Saturated star cores:** filled ring by ring from the rim (from the Tarantula script).
  - **Saturated cores shown neutral white.** The short-wave stretch may reach 3.0 where the long-wave stops at 1.0, so cores went cyan. Above a brightest channel of 0.9 they blend to white (`CORE_WHITE`).
- **Range compression** (from the Tarantula): it only darkens, radius 40 px, threshold 0.6. It touches 0.3 % of the frame (the cluster and the bright rims).
- **Tried, not used:**
  - **Subtracting `BKGLEVEL` only where HDRTAB `BKGSUB` is true** (`match_webb_bg_lean.py --bkgsub flag`).
    - In programme 1227 `BKGSUB` is false for every input, so the pipeline measured each exposure's sky level but did not remove it.
    - Leaving those levels for the fit made larger, detector-sized rectangles.
  - **Sky matching over the whole row profile** (`--band 2049`, 6 rounds): the correction drifted and grew each round.
  - **Per-amplifier constants fitted against F277W** (`objects/ngc-346/tools/amp_levels.py`): no visible change.
- **Published image of the same programme, for comparison:** ESA/Webb `weic2301a`, credit NASA, ESA, CSA, STScI, A. Pagan (STScI). It is 7,884 × 11,451 px, 4.11′ × 5.96′, portrait. Its filters are F200W blue, F277W cyan, F335M orange and F444W red. It is in `webb/src-images/weic2301a-published.jpg`, for comparison only.
- **Matches:** feature for feature at full resolution:
  - the cluster and its arc of ridges;
  - the cavity;
  - the pillars and knots along the lower arc;
  - the star-forming knot on the left;
  - the long straight ridge on the right (it is real, in both).

  See `webb/out/compare-full-ours/crops-*.jpg`.
- **Differs:**
  - Ours is warmer: most of the dust is orange, and only the ionised gas (F187N) and the hot young stars (F115W) bring blue. The published image is pink-lilac with white stars.
  - Ours has darker sky and harder ridges. The published image carries a soft glow over the whole nebula.
- **Known defects:**
  - **Faint bands and soft rectangles in observation 2's faint sky and on the cavity (F187N).**
    - They are a pattern fixed to the detector: amplifier steps of about ±0.7 MJy/sr and bands a third of the detector tall, the same in all 12 dithers.
    - The median of one detector's exposures shows it, and no self-calibration against the mosaic can remove it.
    - It is held below the black point in most of the sky. It can be seen in the left-hand sky and below the nebula at 1.5×; strengths B and C showed it clearly.
  - **The detector-gap strips** (see Cleaning). There is a brightness step at the left edge of the strip about 85 % across the frame, and a slightly softer texture inside the strips.
  - **The join with observation 25** (top left) has a slight change of texture.
  - **About 0.5 % of pixels are clipped white:** star cores and spikes, the cluster's brightest star, and the Paschen-α core of the lower knot.
- **On screen:** the whole frame is height-limited, at 0.274 frame px per master px. Push-ins up to 1.5× hold well (`webb/out/compare-full-ours/frame-*-1.50.png`), with fine, even grain.
- **Worth a camera move** (master pixels, x right, y down):
  - the cluster core, about (7,520, 4,080);
  - the top ridge, about (7,440, 1,840);
  - the lower knot with blue Paschen-α, about (8,360, 5,520);
  - the lower arc and its bright star, about (8,880, 6,640);
  - the star-forming knot on the left, about (5,280, 5,120);
  - the older star field, about (4,480, 3,440).

## Layers

There are six 16-bit grey layers, one per filter. Value = pixel / 65535 × 3.0 (the JSON's `white`), with the range compression already applied.

The rebuild follows the JSON's `finishing` steps:
1. layer × colour × level, summed;
2. local contrast from the blur files;
3. saturation from the tone map;
4. neutral cores;
5. a soft shoulder.

## Credit line

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 1227 (PI Margaret Meixner), from MAST/STScI. Processing: Mind Margins.`

Programme and PI were read from the file headers on 2026-11-29.

## Not committed

These stay out of git:
- `webb/src-images/`: 76 GB of `i2d` and `crf`, plus the published JPG.
- `webb/out/`, which holds:
  - the matched mosaics (16 GB);
  - the caches (`cache-b1-matched/` 3.6 GB, `cache-b4-matched/`);
  - the strength variants A, B and C, and the review sheets;
  - the crops and frames;
  - the layers (about 780 MB).
