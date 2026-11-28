# Cosmic Cliffs in the Carina Nebula (NGC 3324) — our Webb NIRCam colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `webb-nircam-6-filters.png` here is reduced to 7,680 × 4,402 px. The full-size image (13,955 × 7,998 px) is the release file `cosmic-cliffs-webb-nircam-6-filters-full.png`.
- **Filter layers (webb):** release file `cosmic-cliffs-webb-layers.zip` (976 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Status: master approved by the user on 2026-11-28.** Pilot 1 of the star-forming nebulae (`../../tests/star-forming/README.md`). The master is 99.3 MB, over `publish.py`'s 95 MB line, so publishing puts a copy reduced to 7,680 px in the public repository and the full file in a release. The filter layers are in `webb/out/layers/` (6 filters, their blurred copies and `cosmic-cliffs-webb-ours-layers.json`; the JSON names the master by its build name, `cosmic-cliffs-webb-ours.png`, which is byte-identical).

Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27 and 28.

## `webb-nircam-6-filters.png`

- **Size:** 13,955 × 7,998 px, 0.0312″/px (7.26′ × 4.16′). Orientation: the detector frame, north 102.4° right of vertical, the published image's orientation (its page: 103.0°).
- **Data:** James Webb Space Telescope, NIRCam, programme 2731 (PI Klaus M. Pontoppidan), "JWST Early Release Observation 5", observed 2022-06-03 (09:40 to 14:55 UT). Level-3 mosaics (`i2d`) from MAST, pipeline 3.0.0 (`jwst_1584.pmap`): `jw02731-o001_t017_nircam_clear-f090w_i2d.fits`, `..._clear-f187n_...`, `..._clear-f200w_...`, `..._clear-f335m_...`, `..._clear-f444w_...`, `jw02731-o001_t017_nircam_f444w-f470n_i2d.fits`. 15 exposures per filter, 3,221 s each (5,798 s for F187N and F470N). Read from MAST and the file headers on 2026-11-27.
- **Filters and colours:**

| Filter | Light | Display colour | Published colour |
|---|---|---|---|
| F090W | 0.90 µm: starlight, light scattered by dust, ionised gas | blue | blue |
| F187N | 1.87 µm: Paschen-α, ionised hydrogen | azure | cyan |
| F200W | 2.00 µm: starlight, hot dust | green (hard stretch: stars and bright rims) | green |
| F335M | 3.35 µm: PAH, carbon molecules on dust grains | cream-yellow (hard stretch: highlights) | orange |
| F444W | 4.44 µm: warm dust | orange-red (soft stretch: the body of the cliffs) | red |
| F470N | 4.70 µm: molecular hydrogen and warm dust | red | yellow |

- **Made with:**
  1. `python -I tools/fetch_cosmic_cliffs.py objects/cosmic-cliffs/webb/src-images` (19.1 GB, about 1¾ hours)
  2. `python -I tools/combine_cosmic_cliffs.py objects/cosmic-cliffs/webb/src-images objects/cosmic-cliffs/webb/out --bin 1 --layers`. Stage 1 takes 21 min and the colour stage 12 min, peak memory 7.8 GB; `--reuse` skips stage 1. `--bin 4` makes a quarter-size preview in 2.5 min (30 s with `--reuse`).
  3. `python -I objects/cosmic-cliffs/tools/compare.py objects/cosmic-cliffs/webb/out/cosmic-cliffs-webb-ours.png objects/cosmic-cliffs/webb/src-images/weic2205a-published.jpg objects/cosmic-cliffs/webb/out/compare` writes crops beside the published image and the 3840×2160 frames.
- **Sky level:** this frame has no empty sky. Each filter's darkest 64-px blocks (0.5th percentile) are its black: the dust lanes for the short-wave filters, the cavity for the long-wave ones. Why, and what the alternative looks like: `../../tests/star-forming/README.md`.
- **Not done:** the detector-step fix (`match_webb_bg.py`). It would need 56.6 GB of `crf` inputs for the three short-wave filters. Over a frame filled with bright nebula, no step shows at full size or in a 1.5× push-in. `destripe` removes the 1/f bands.
- **Published image of the same data, for comparison:** ESA/Webb `weic2205a` (credit NASA, ESA, CSA, and STScI).
- **Matches:** the ridge, the "finger" pillar, the dust lanes and the stars, feature for feature at full resolution (`webb/out/compare/crops-*.jpg`).
- **Differs:**
  - The warm colours are in wavelength order (F335M yellow, F444W orange, F470N red), where the published image gives F470N yellow. Overall the cliffs come out rust and cream, as in theirs.
  - The published image darkens the top-left corner almost to black. Ours keeps the cavity's blue to the edge.
  - Ours is slightly sharper and cooler at full size.
- **Known defects:**
  - A faint vertical line about 5 px wide at master x 5,665, through the cavity. It is in four filters, including the long-wave ones from other detectors, so it is real light: a star's diffraction spike. It is left in, as the published images leave spikes.
  - A few single red pixels in the dust lanes (as in the published image).
  - The frame edges are cut to the rectangle every filter covers, so no ragged edge remains.
- **On screen:** whole frame at 0.27 frame px per master px. Push-ins up to 1.5× hold well (`webb/out/compare/frame-ridge-1.50.png`).
- **Worth a camera move** (master pixels, x right, y down):
  - the ridge and its bright star, about (6,280, 3,040);
  - the "finger" pillar, about (2,790, 2,400);
  - the dark dust lane, about (4,740, 5,600);
  - the cliff face on the right, about (11,440, 3,600).

## Credit line

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 2731 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.`

Programme and PI were read from MAST on 2026-11-27.

## Not committed

`webb/src-images/` (19.1 GB) and `webb/out/`: the caches (`cache-b1/`, 4 GB; `cache-b4/`), the quarter-size tuning runs, the sky comparison, the crops and frames, and the layers (931 MB).
