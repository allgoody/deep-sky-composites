# Tarantula Nebula (30 Doradus, NGC 2070): our Webb NIRCam colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `tarantula-webb-layers.zip` (826 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The six-filter master is `webb-nircam-6-filters.png` (13,935 x 8,009 pixels). The star-forming nebulae video uses ESA/Webb’s `weic2212a`.

Rebuild from the full-size stage-1 cache in `webb/out/cache-b1/`.

```
python -I tools/combine_tarantula.py objects/tarantula/webb/src-images objects/tarantula/webb/out --bin 1 --reuse --layers --name webb-nircam-6-filters
python -I objects/tarantula/tools/compare.py objects/tarantula/webb/out/webb-nircam-6-filters.png objects/tarantula/webb/src-images/weic2212a-published.jpg objects/tarantula/webb/out/review-full
python -I tools/review_tarantula.py
python -I tools/review_tarantula.py --check-layers
```

The build writes the PNG into `webb/out/`. The lab master above is a byte-for-byte copy. The preview is `webb/out/preview.jpg`. The six 16-bit grey layers, reduced blur files, reduced tone map and JSON reconstruction settings are in `webb/out/layers/`. The tone map controls saturation in the brightest regions. Range compression is already applied to the layers.

Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-28.

## The published image used in the video

- **ESA/Webb `weic2212a`, "Tarantula Nebula (NIRCam Image)"**, 14,557 × 8,418 px, released 2022-09-06. [esawebb.org/images/weic2212a](https://esawebb.org/images/weic2212a/), read 2026-11-28.
- **Credit:** `NASA, ESA, CSA, and STScI`. The licence is CC BY 4.0, and the credit must be visible on screen or in an end credit, not only in the description (`research/data-terms.md`, section 3).
- **Filters, as its page lists them:** F090W blue, F200W green, F470N orange, F444W red. F187N and F335M are not used.
- **The page gives no orientation.** Correlation shows it is our grid flipped vertically and turned 180°, drawn 4% finer (scaled by 0.960 it lands on ours; `tools/align.py`).
- The large JPG is in `webb/src-images/weic2212a-published.jpg`.

## Our composite

- **Size:** 13,935 × 8,009 px, 0.0312″/px (7.25′ × 4.17′), the F090W mosaic's own grid. Shown in the published image's orientation: the grid flipped vertically, then turned 180°. R136 is at master (7,961, 4,433).
- **Data:**
  - James Webb Space Telescope, NIRCam, programme 2729 (PI Klaus M. Pontoppidan), "JWST Early Release Observation 3", observation 1, target NGC-2070.
  - Observed 2022-06-02 21:48 to 2022-06-03 04:31 UT.
  - Level-3 mosaics (`i2d`), pipeline 3.0.0 (`jwst_1584.pmap`): `nircam_<filter>_i2d.fits` in `webb/src-images/`. 15 exposures per filter, 3,650 to 3,865 s each (5,798 s for F187N and F470N). 160 detector inputs per short-wave filter, 40 per long-wave filter; both modules.
  - Checked the FITS headers again on 2026-12-17. The source filenames in MAST for the first five filters follow `jw02729-o001_t001_nircam_clear-<filter>_i2d.fits` using lowercase filter names. The sixth is `jw02729-o001_t001_nircam_f444w-f470n_i2d.fits`.
- **Filters and colours:**

| Filter | Light | Display colour | Published colour |
|---|---|---|---|
| F090W | 0.90 µm: starlight, scattered light, ionised gas | blue | blue |
| F187N | 1.87 µm: Paschen-α, ionised hydrogen | azure | not used |
| F200W | 2.00 µm: starlight, hot dust | green | green |
| F335M | 3.35 µm: PAH, carbon molecules on dust grains | cream-yellow | not used |
| F444W | 4.44 µm: warm dust | orange-red (soft stretch) | red |
| F470N | 4.70 µm: molecular hydrogen and warm dust | red | orange |

- **Made with `tools/combine_tarantula.py`,** a copy of `combine_cosmic_cliffs.py`:
  - Stage 1 (read, fill cores, reproject) takes 25 min; the colour stage about 12 min; peak 6.3 GB.
  - `--bin 4` makes a quarter-size preview (6 min; 30 s with `--reuse`).
  - `--region x0,y0,x1,y1` builds one window of the master at full size in 20 s to 2 min, for crops and push-in frames.
  - Overrides for tuning: `TA_<SETTING>` and `TA_<SETTING>_<FILTER>`, for example `TA_SAT=1.5`.
- **Tools in `tools/`:**
  - `align.py` finds the published image's orientation and scale.
  - `compare.py` makes crops beside the published image and the 3840×2160 frames.
  - `side.py` puts one window of several builds side by side.
- **Sky level:** each filter's darkest 64-px blocks, as on the Cosmic Cliffs.
- **White points:** percentiles of the frame (99.7 for F090W and F187N, 99 for the others). The Cosmic Cliffs' fixed white points burnt out F187N here: the Tarantula's Paschen-α is about 20 times brighter.
- **Not done: the detector-step fix (`match_webb_bg.py`).**
  - Its `crf` inputs are downloaded (480 files, 56 GB), but with 160 inputs per filter the script would need about 35 GB of memory.
  - No step shows in the colour image, even brightened 2.2×: the nebula covers them. A very hard grey stretch of each short-wave filter shows faint vertical detector edges near both short sides.
- **R136 and the saturated stars:** see "Saturated clusters" in `../../tests/star-forming/README.md`. In short:
  - Saturated cores are found from the weight map alone and filled inward from their own rim.
  - Range compression darkens only the cluster and the brightest knots.
  - The long-wave filters stay capped, and saturation falls where the compression is strong.
- **Three strengths** were compared (`webb/out/review/`):

| | Local contrast | Saturation | Black point | Clipped pixels, 1.5× R136 frame (any channel / all white) |
|---|---|---|---|---|
| A (chosen) | 0.35 | 1.35 | 1.2 × noise | 2.9 % / 1.4 % |
| B | 0.6 | 1.5 | 2.0 × noise | 3.6 % / 1.8 % |
| C | 0.9 | 1.65 | 3.0 × noise | 4.3 % / 2.2 % |

  The clipped pixels are almost all bright star cores. No grain shows in a 1.5× frame of A or B; C mottles slightly in the faint dust.

- **Compared with the published image:**
  - **Matches:** the cavity, the ridges, the bubble below the cluster, the dust lanes, the spiked star and the stars, feature for feature at full resolution.
  - **Differs:**
    - R136 is resolved into separate stars to its centre, with a soft pale-blue glow. The published image has a brighter white-blue core.
    - Our cluster stars are lavender-white; theirs are blue.
    - Our gas is grey-violet where theirs is cream, and our dust is rust-orange (6 filters in wavelength order) where theirs is red.
    - Our cavities are darker.
- **Known defects:**
  - A few small red single-filter specks on dark sky (long-wave), as on the Cosmic Cliffs.
  - Our frame is cut a little tighter at the top: two bright stars just above it show only their spikes.
- **On screen:** the whole frame at 0.27 frame px per master px. A 1.5× push-in on R136 holds (`webb/out/review/frame-r136-1.50-strength-A.png`).
- **Worth a camera move** (master pixels, x right, y down):
  - R136, (7,961, 4,433);
  - the spiked star, about (6,700, 3,740);
  - the embedded cluster in the dust at the top, about (6,100, 1,230);
  - the bubble below the cluster, about (8,070, 6,470).

## Full-size checks on 2026-12-17

The cached full build with layers took 802 seconds and used 8.5 GB peak working memory. Recombining the six exported layers, their blur files and the tone map at 661,424 sample positions gave a mean absolute difference of 0.012 levels per 8-bit channel, with a maximum of one level.

All six cached linear images are finite and all six processed coverage masks are complete throughout rows 272–8280 and columns 192–14126 of the original grid. These are inclusive, zero-based bounds before display orientation. The all-NaN stripe-estimation warning comes from uncovered blocks outside this rectangle.

The inspection sheets in `webb/out/review-full/` include `overview.jpg` (ours above ESA/Webb), `inspection.png` (native crops in pairs, ours left), and `frames.jpg` (whole field and five 1.5× views). Individual 3840 × 2160 Lanczos PNGs are kept there. The whole-field frame preserves aspect ratio with small black side margins. The press reference is scaled to 96% and shifted by (−32, −24) pixels for approximate comparison.

The fresh R136 crop differs from the earlier chosen strength A crop by at most one 8-bit level per channel, with mean absolute difference 0.118. The newly generated 1.5× R136 frame reaches 255 in at least one channel at 2.44% of pixels and in all channels at 0.63%. The older strength comparison above refers to the previous trial frames. The cluster remains resolved at 1.5×, with pale blue glow in the centre. The brightest diffraction spikes show coloured fringes and the saturated spiked star has a small blue-white core artifact. No major seam appeared in the inspected frames. The differences in the dust and cluster colours described above remain.

## Credit lines

- Published image: `NASA, ESA, CSA, and STScI` (CC BY 4.0, visible on screen or in an end credit).
- Our composite: `Data: NASA/ESA/CSA James Webb Space Telescope, programme 2729 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.` Programme and PI were read from the file headers on 2026-11-28.

## Not committed

`webb/src-images/` (71 GB: 6 `i2d`, 480 `crf`, the published JPG) and `webb/out/`: the caches (`cache-b1/`, 3.7 GB; `cache-b4/`), previews, region builds, comparisons and the review sheets.
