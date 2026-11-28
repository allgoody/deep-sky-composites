# Horsehead Nebula (Barnard 33), top of the head — our Webb NIRCam colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `horsehead-webb-layers.zip` (23 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Status: master approved by the user on 2026-11-28 ("strong" of three strengths).** Made for the star-forming nebulae video (chapter 1: the close Webb view and its colour moment). The filter layers are in `webb/out/layers/` (5 filters, their blurred copies and `horsehead-webb-ours-layers.json`, the Cosmic Cliffs' form; the JSON names the master by its build name, `horsehead-webb-ours.png`, which is byte-identical).

Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-28.

## `webb-nircam-5-filters.png`

- **Size:** 2,026 × 2,040 px, 0.063″/px (2.13′ × 2.14′, the whole NIRCam long-wave field). 4.1 MB, so `publish.py` needs no reduced copy.
- **Orientation:** the published image's: north 112.2° left of vertical (weic2411a). The archive's grid is the detector frame (PA 68.0°); the columns are mirrored for display, checked by correlation with the published image (r = 0.77; every other flip or turn below 0.25).
- **Data:** James Webb Space Telescope, NIRCam, programme 1192 (PI Karl Misselt), "Physics and Chemistry of PDR Fronts", observation 15 (`HORSEHEAD-FILAMENT-IMAGING`), observed 2023-01-30 (07:03 to 10:27 UT), module B, one pointing with 3 dithers. Level-3 mosaics (`i2d`) from MAST, pipeline 3.0.0 (`jwst_1584.pmap`):
  `jw01192-o015_t015_nircam_clear-f250m_i2d.fits`, `..._clear-f300m_...`, `..._clear-f335m_...`, `jw01192-o015_t015_nircam_f405n-f444w_i2d.fits`, `jw01192-o015_t015_nircam_f444w-f470n_i2d.fits` (saved locally as `nircam_<filter>_i2d.fits`). Effective exposure 1,095 s (F250M, F300M, F335M) and 1,578 s (F405N, F470N). Read from MAST (TAP service) and the file headers on 2026-11-28. MIRI data of the programme exist and were not used.
- **Filters and colours:**

| Filter | Light | Display colour | Published colour (weic2411a) |
|---|---|---|---|
| F250M | 2.50 µm: starlight and dust continuum | blue | blue |
| F300M | 3.00 µm: continuum at the water-ice band | cyan | cyan |
| F335M | 3.35 µm: PAH, carbon molecules on dust ("soot") | yellow-green | green |
| F405N | 4.05 µm: Brackett-α, ionised hydrogen | orange | red |
| F470N | 4.70 µm: molecular hydrogen (H₂) and warm dust | red | red |

What each filter records: the filter table of the ESA/Webb page and the NIRCam filter documentation.

### Why these filters, and why no Paschen-α

The video's colour moment is ionised hydrogen, H₂ and PAH. The brief named Paschen-α (F187N), and the H₂ filter at 2.12 µm (F212N) would have been the natural partner. **Both are short-wave filters, and every short-wave mosaic of this observation has an empty cross about 130 px (4″) wide**: the gaps between the four detectors, which 3 dithers do not cover (measured in F090W, F187N and F212N: columns 2,134–2,265 and rows 2,108–2,235 have under 50% coverage). Its vertical arm runs straight through the mane. There is no other Horsehead observation in the programme to fill it (the other NIRCam observation, 7, is NGC 7023). Filling 130 px across the bright edge would be invented structure, so the user chose (2026-11-28) the long-wave camera alone, which has one detector per module and no gap:

- **ionised hydrogen:** Brackett-α (F405N) instead of Paschen-α. Same gas, same physics; the narration says "hydrogen that has lost its electrons", so only an on-screen label changes.
- **H₂:** F470N. Much of its light is warm dust; the H₂ shows as the thin red-pink rim along the very edge.
- **PAH:** F335M.
- **Two more, for depth and star colour:** F250M (the shortest long-wave filter: stars and galaxies get blue, the head gets its cool body) and F300M.
- **Left out:** F430M (with it, six filters spread the hues so that the hydrogen glow came out cream on a cream head), F323N (a second H₂ line), and the 7 short-wave filters (the gaps).

The cost: the long-wave pixels are 0.063″, twice the short-wave 0.031″, so the master is a quarter of the pixels the short-wave camera would have given.

- **Made with:**
  1. the bulk-download session's files in `webb/src-images/` (14 `i2d`, 4.4 GB, plus 84 short-wave `crf` files, 9.3 GB, which ended up not used)
  2. `python -I tools/combine_horsehead.py objects/horsehead/webb/src-images objects/horsehead/webb/out --bin 1 --layers` (defaults: the five filters, `--strength strong`). The first run reads and reprojects (about 2 min for all 14 mosaics, cached per filter in `out/cache-f335m-b1/`); the colour stage then takes 20 s, peak memory 0.4 GB.
  3. `python -I objects/horsehead/tools/frames.py <dir> strong=objects/horsehead/webb-nircam-5-filters.png` writes the full-resolution crops and the 3840×2160 frames (plain Lanczos).
  4. `python -I objects/horsehead/tools/rebuild_check.py objects/horsehead/webb/out/layers objects/horsehead/webb/out/layers/horsehead-webb-ours-layers.json objects/horsehead/webb-nircam-5-filters.png`: the layers rebuild the master to a mean difference of 0.001/255, max 1.
- **Sky level:** each filter's black is a percentile of its 64-px block medians. The darkest blocks (0.5th percentile, the Cosmic Cliffs' rule) lie inside the head; above it, the open field carries a faint even glow in every filter, which gave the whole sky an olive cast. So the continuum and PAH filters take their 20th percentile (the open field goes black, as in the published image), and Brackett-α its 30th, so its glow shows in front of the edge and fades upward instead of tinting the whole field. What is taken away is a faint uniform glow over the field; the structure is untouched.
- **Strength "strong":** softening ×2.2 (closer to linear: darker middle tones), black point 1.8 × noise, local contrast 0.8 (blur 19.8 px), saturation 1.3, white points at the 99.3rd percentile, a soft shoulder from 0.7 (width 0.3). Soft and medium versions are in `webb/out/v-soft.png`, `v-medium.png`.
- **Not done:** the detector-step fix (`match_webb_bg.py`): it is for the short-wave filters, which are not used. `destripe` takes out the read-noise bands of the long-wave filters.
- **Published image of the same data, for comparison:** ESA/Webb [weic2411a](https://esawebb.org/images/weic2411a/), "Horsehead Nebula (NIRCam image)", released 2024-04-29, 4,159 × 4,187 px, credit "ESA/Webb, NASA, CSA, K. Misselt (University of Arizona) and A. Abergel (IAS/University Paris-Saclay, CNRS)". Its page lists 1.4, 2.5, 3.0, 3.23, 3.35, 4.05, 4.3 and 4.7 µm (F140M, F250M, F300M, F323N, F335M, F405N, F430M, F470N). Saved as `webb/src-images/weic2411a-published.jpg`.
- **Matches:** the outline of the head, the layered bright band behind the edge, the dark interior with its dust filaments, the bright star and its spikes, the background galaxies, feature for feature (`webb/out/cmp-*.jpg`).
- **Differs:**
  - Theirs has a blue-white head and a red hydrogen glow over the whole lower field; ours is cream and gold on the head (PAH and H₂ in wavelength order) with an orange glow close to the edge, and black sky above.
  - Theirs is drawn at about 0.031″/px (4,159 px; their F140M is a short-wave filter); ours is at the long-wave 0.063″/px.
- **Known defects:**
  - **Clipped whites:** 1.5% of the frame, 2.1% of the head: patches in the brightest band of the mane on the left (about 39,000 px together, the largest patch 20,600 px), where fine texture is lost (`webb/out/compare-strengths/clipped-whites.jpg`). The stars' cores clip as well.
  - **A dark band** a few pixels wide along the outside of the edge on the right, from the strong local contrast. Not in the sky.
  - **Grain** in the orange hydrogen glow; visible at 1.9× and more.
  - A thin red-pink rim along the edge: F470N (H₂) light at the edge itself. It is real light, but part of it may be F470N's wider star image; it is left in.
  - A faint vertical line above the head, under the bright star: its diffraction spike, real light, left in.
  - The faint streaks that run off the edge into the light (narration ¶5) are in F335M only, about 1% of its white point. They do not show in the master. The F335M layer is 16-bit; a hard stretch of that layer in the video shows them (stretch the layer from about 0.0 to 0.02).
- **On screen (4K):**
  - The whole square master at the frame's height: 1.06 frame px per master px. A push-in to 1.5× from there ends at 1.59: holds.
  - Filling a 16:9 frame's width: already 1.90 frame px per master px (the widest frame, `compare-strengths/frame-widest-strong.png`). Push in no more than about 1.05× from there. **A 1.5× push-in on the full-width frame ends at 2.84 and is visibly soft** (`frame-push-1.5-mane-top-strong.png`).
- **Worth a camera move** (master pixels, x right, y down):
  - the top of the mane, about (900, 1,350); the edge runs from (100, 1,470) over the top to (1,600, 1,780) on the right;
  - the bright star, about (870, 300);
  - the hydrogen glow in front of the edge on the left, about (250, 1,150);
  - the dark interior with its dust filaments, about (900, 1,850).

## Layers for the video

`webb/out/layers/`: `horsehead-webb-ours-<filter>.png` (16-bit grey, value 65535 = `white` 1.3), `-blur.png` copies (Gaussian 19.8 px, reduced by 8) and `horsehead-webb-ours-layers.json`, in the Cosmic Cliffs' form, which `../astrophisics/long/03-star-forming-nebulae/tools/prep_layers.py --form webb` reads. Two differences from the Cosmic Cliffs that a renderer must take from the JSON, not assume:

- the local-contrast blur is 19.8 master px (`blur.sigma_px`), not 40, because the master is at the long-wave scale; `prep_layers.py` rebuilds its blur files at a fixed 40 px;
- the shoulder is knee 0.7, width 0.3 (`finishing.shoulder`), not 0.8 / 0.2.

For the colour moment: Brackett-α is `f405n`, H₂ `f470n`, PAH `f335m`.

## Credit line

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 1192 (PI Karl Misselt), from MAST/STScI. Processing: Mind Margins.`

Programme and PI were read from MAST and the file headers on 2026-11-28.

## Not committed

`webb/src-images/` (14 GB) and `webb/out/`: the caches, the tuning runs, the comparisons, crops and frames, and the layers (23 MB).
