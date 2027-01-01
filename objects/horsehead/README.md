# Horsehead Nebula (Barnard 33) — our Euclid, Hubble and Webb colour composites

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Licence of this image

**Commercial use is not confirmed.** This applies to the Euclid image `euclid-vis-nisp-4-bands.png`, its preview and the Euclid layer ZIP. The Hubble image has its own CC BY 4.0 credit, given below, and the Webb image is not affected.

ESA's pages disagree about the data. The [Early Release Observations page](https://www.cosmos.esa.int/web/euclid/ero-credits) calls them "open and free to use" with credit and names no licence. The [ESA archive terms](https://www.cosmos.esa.int/web/esdc/terms-and-conditions) and [IRSA](https://irsa.ipac.caltech.edu/data_use_terms.html), which also serves the files, put Euclid data under CC BY-NC 3.0 IGO and mention no exception. Until ESA confirms, ask data.licences@esa.int before any commercial use.

Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle this question. Keep this credit, and say what you changed:

> Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 (doi:10.57780/esa-qmocze3). Processing: Mind Margins.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (euclid):** release file `horsehead-euclid-layers.zip` (193 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.
- **Filter layers (hubble-ir):** release file `horsehead-hubble-ir-layers.zip` (25 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.
- **Filter layers (webb):** release file `horsehead-webb-layers.zip` (23 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Three masters, each built from public data, one display colour per filter in wavelength order (shortest bluest); all colour comes from adding the exposures:

1. **`euclid-vis-nisp-4-bands.png`**: the whole head in its cloud, with NGC 2023, from Euclid's Early Release Observations (4 bands). Approved by the user on 2026-12-17 (the wide frame of two shown).
2. **`hubble-ir-2-filters-mosaic.png`**: the whole head, sharper, from the Hubble Heritage WFC3/IR mosaic (2 filters). Approved by the user on 2026-12-17.
3. **`webb-nircam-5-filters.png`**: the top of the head up close, Webb NIRCam (5 filters). Approved on 2026-11-28; details below.

The Euclid and Hubble masters are made by `tools/combine_horsehead_wide.py` (new on 2026-12-17; its own stretch, colour and finishing, after `combine_horsehead.py`), compared with `tools/compare_horsehead_wide.py`. Processing: Mind Margins, 2026-12-17.

## `euclid-vis-nisp-4-bands.png`

- **Size:** 5,230 × 5,602 px, 0.30″/px (26.2′ × 28.0′), 48.5 MB, so `publish.py` needs no reduced copy.
- **Orientation:** the published image's (ESA, "Euclid's view of the Horsehead Nebula"): north 90° left of vertical, east down, so the head points up. The archive's grid is north up, east left; it is turned a quarter turn counter-clockwise, checked by correlation with the published image (r = 0.65; every other turn or mirror 0.35 or less).
- **Frame:** centre RA 85.2636°, Dec −2.3925°, cut from the NISP grid (pixels x 1,748–7,548, y 5,800–11,500 of 12,000), less a 198-px strip at the field's edge that not every band covers. It holds the whole head, the bright edge of IC 434 and its glow, the dark cloud below the head and NGC 2023.
- **Data:** Euclid, Early Release Observations programme ERO-02 ("A first glance at free-floating baby Jupiters with Euclid", lead scientist E. Martín, Instituto de Astrofísica de Canarias), field Horsehead, observation 65770, observed 2023-10-02 (4 exposures starting 11:42, 12:01, 12:20 and 12:40 UT, read from the stacks' headers). The extended-emission ("LSB") stacks of the ERO public data release (DR3, public since 2024-05-23), made by the ERO pipeline (Cuillandre et al. 2024, section 6.2): `Euclid-VIS-ERO-Horsehead-LSB.DR3.fits` (36,000 × 36,000 px, 0.1″/px) and `Euclid-NISP-{Y,J,H}-ERO-Horsehead-LSB.DR3.fits` (12,000 × 12,000 px, 0.3″/px). Downloaded on 2026-12-17 from NASA IRSA (`irsa.ipac.caltech.edu/data/Euclid/ERO/images/Horsehead/ERO-Horsehead/`, the same products as ESA's `euclid.esac.esa.int/dr/ero/`, whose download server had an expired certificate that day). DOI of the release: 10.57780/esa-qmocze3.
- **Filters and colours:**

| Filter | Light | Display colour |
|---|---|---|
| VIS | 550–920 nm: one wide visible-to-near-infrared band (includes hydrogen-α); starlight, the glow of IC 434 | blue |
| Y | 0.95–1.21 µm: near-infrared; starlight, light scattered by dust | green |
| J | 1.17–1.57 µm: near-infrared; starlight, light scattered and given off by dust | orange |
| H | 1.52–2.02 µm: near-infrared; starlight, dust | red |

  Band edges: VIS from Euclid Collaboration: Cropper et al. 2025 (A&A 697, A2), "a passband from 550–920 nm"; Y, J, H are the 50 % cut-on / cut-off wavelengths of Euclid Collaboration: Schirmer et al. 2022 (A&A 662, A92). Colours as RGB: VIS (0.12, 0.35, 1.00), Y (0.10, 0.85, 0.40), J (1.00, 0.55, 0.08), H (1.00, 0.12, 0.08); levels 0.7, 0.5, 0.45, 0.45 (white balance 1.03, 0.97, 0.97).

- **Made with** (from the `composites-lab` root):
  1. the files in `euclid/src-images/` (4 stacks, 6.9 GB; plus ESA's published JPEG);
  2. `HH_LOOKS=objects/horsehead/euclid/looks.json python -I tools/combine_horsehead_wide.py euclid objects/horsehead/euclid/src-images objects/horsehead/euclid/out --bin 1 --box 85.2636,-2.3925,29,28.5 --look n1 --rot90 1 --layers` (about 8 min; `--reuse` skips stage 1; `--bin 4` makes a quarter-size preview in seconds). VIS is block-averaged 3 × 3 and reprojected (bilinear) onto the NISP grid, so the master is at NISP's 0.3″.
  3. `python -I objects/horsehead/tools/rebuild_check.py objects/horsehead/euclid/out/layers objects/horsehead/euclid/out/layers/horsehead-euclid-ours-layers.json objects/horsehead/euclid-vis-nisp-4-bands.png`: mean difference 0.001/255.
- **Cleaning (instrument only):**
  - **VIS bleed trails:** charge running along the CCD columns from saturated stars, in VIS only. Taken out where VIS has narrow east-west excess that J does not have, in lines at least 15″ long within 12° of the columns, touching one of the brightest stars; there VIS takes the light beside the trail (east-west median). Star cores are left as they are. 0.12 % of the pixels. The head's bright rim and NGC 2023, which also have VIS-only light, are not touched (checked on a map of the replaced pixels).
  - **Single-band hits in Y, J, H** (cosmic rays and hot pixels where the detector gaps leave fewer than 4 exposures): a pixel sharp in one band (4.5 × noise + 25 % of the local level) with nothing sharp within 2 px in any other band is replaced by its 7-px median: 0.09 %, 0.12 % and 0.17 % of the pixels. VIS is not cleaned this way, so faint objects seen only in VIS stay.
  - Empty saturated star cores filled with the brightest value on their rim (528 in VIS, 553 in each NISP band).
- **Stretch ("n1"):** black at the 2nd percentile of 64-px block medians (the dark cloud); white at the 99.5th percentile of a 7-px median (the nebula, not the star cores, which crowd this field); asinh softening 0.05, smooth toe 1.5 × noise, local contrast 0.4 (40 px), saturation 1.6, soft shoulder from 0.75.
- **Published image of the same data, for comparison:** ESA, "Euclid's view of the Horsehead Nebula", published in November 2023 (ESA Multimedia, `Images/2023/11/`; the page gives no day), 8,200 × 8,200 px JPEG (the page says 8,800 × 8,800), credit "ESA/Euclid/Euclid Consortium/NASA, image processing by J.-C. Cuillandre (CEA Paris-Saclay), G. Anselmi", licence CC BY-SA 3.0 IGO or ESA Standard Licence. https://www.esa.int/ESA_Multimedia/Images/2023/11/Euclid_s_view_of_the_Horsehead_Nebula . Its page: VIS, Y and H (blue, green, red, around 0.7, 1.1 and 1.7 µm). Saved as `euclid/src-images/Euclid_s_view_of_the_Horsehead_Nebula.jpg`.
- **Matches:** the head and its mane, the edge of IC 434 with its folds, the dark cloud and the small dark globule below the head, NGC 2023, the bright stars, the faint background galaxies.
- **Differs:**
  - Theirs is the whole field (about 0.7°) from 3 bands; ours is a 26′ × 28′ cut from 4.
  - Their glow over the edge is violet and the cloud red; ours is blue over the edge and orange-brown in the cloud (J and H each have their own colour).
- **Known defects:**
  - Faint green arcs around the two brightest stars, and a few small blue discs near bright stars: optical ghosts of the telescope. ESA's page notes the ghosts too. Left in.
  - A few thin straight streaks and one short orange bar, about 1′ from the frame's left edge (north), in the strips the detector gaps leave with fewer exposures. Visible at full size only.
  - One master pixel on the top row is black where the layers are not (a star at the frame edge, covered by one band only).

- **Credit line:** `Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 (doi:10.57780/esa-qmocze3). Processing: Mind Margins.`

## `hubble-ir-2-filters-mosaic.png`

- **Size:** 2,626 × 2,872 px, 0.128″/px (5.6′ × 6.1′), 13.6 MB.
- **Orientation:** the drizzled mosaic's own grid, which is the published image's (heic1307a, head up), checked by correlation (r = 0.84; every other turn or mirror 0.53 or less).
- **Data:** Hubble Space Telescope, WFC3/IR, proposal 12812 (PI Z. Levay), Hubble Heritage, "An Infrared Mosaic of the Horsehead Nebula": a 3 × 3 mosaic, one tile per orbit, observed 2012-10-22 to 2012-11-07. The drizzled mosaics of the Hubble Heritage high-level science product (Mack et al. 2013, MAST), `hlsp_heritage_hst_wfc3-ir_horsehead_{f110w,f160w}_v1_drz-{sci,wht}.fits` (3,239 × 3,346 px, electrons/s). 18 exposures per filter, 552.94 s each (F110W) and 702.94 s each (F160W): 9,953 s and 12,653 s in all. Read from the file headers and the product's README on 2026-12-17. Downloaded from `archive.stsci.edu/pub/hlsp/heritage/horsehead/` on 2026-12-17.
- **Filters and colours:**

| Filter | Light | Display colour |
|---|---|---|
| F110W | 1.15 µm (pivot), wide YJ band, 0.44 µm wide: starlight, light scattered by dust | azure |
| F160W | 1.54 µm (pivot), H band, 0.27 µm wide: starlight, dust | orange |

  Pivot wavelengths and widths from the product's README (Table 1). Colours as RGB: F110W (0.15, 0.55, 1.00), F160W (1.00, 0.50, 0.08), level 0.95 each (white balance 1.09, 1.00, 1.03). Two filters give a two-colour picture: blue where the shorter band is relatively bright (the lit edges, the glow over the head), orange where the longer one is (the dusty body).

- **Made with:**
  1. `HH_LOOKS=objects/horsehead/hubble-ir/looks.json python -I tools/combine_horsehead_wide.py hubble objects/horsehead/hubble-ir/src-images objects/horsehead/hubble-ir/out --bin 1 --look d --layers` (12 s).
  2. `rebuild_check.py` as above: mean difference 0.002/255.
- **Cleaning:** 220 (F110W) and 215 (F160W) empty star cores filled from their rim; three larger empty patches at the mosaic's edge (masked detector blobs, up to 1,250 px) are left uncovered, and the frame is the largest rectangle both filters cover.
- **Stretch ("d"):** black at the 2nd percentile of 64-px block medians; white at the 99.7th percentile; asinh softening 0.04; local contrast 0.45; saturation 1.8.
- **Published image of the same data, for comparison:** ESA/Hubble heic1307a, "New infrared view of the Horsehead Nebula — Hubble’s 23rd anniversary image", released 2013-04-19, 2,704 × 2,826 px, credit "NASA, ESA, and the Hubble Heritage Team (AURA/STScI)", CC BY 4.0. https://esahubble.org/images/heic1307a/ . Saved as `hubble-ir/src-images/heic1307a.jpg`.
- **Matches:** feature for feature: the mane and its lit rim, the folds of the neck, the bright star at the top of the head, the pale arc across the bottom, the background galaxies.
- **Differs:** theirs has a red body and cyan edges with a blue glow over the sky; ours is orange and blue-white, with a darker sky. Theirs is slightly wider at the sides.
- **Known defects:** the bright star at the top edge is cut by the frame; faint vertical banding in the darkest sky at full size; one top-row pixel as in the Euclid master.

- **Credit line:** `Data: NASA/ESA Hubble Space Telescope, proposal 12812 (PI Z. Levay); Hubble Heritage high-level science product (Mack et al. 2013), from MAST/STScI. Processing: Mind Margins.`

## `webb-nircam-5-filters.png`

**Status (Webb): master approved by the user on 2026-11-28 ("strong" of three strengths).** Made for the star-forming nebulae video (chapter 1: the close Webb view and its colour moment). The filter layers are in `webb/out/layers/` (5 filters, their blurred copies and `horsehead-webb-ours-layers.json`, the Cosmic Cliffs' form; the JSON names the master by its build name, `horsehead-webb-ours.png`, which is byte-identical).

Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-28.


- **Size:** 2,026 × 2,040 px, 0.063″/px (2.13′ × 2.14′, the whole NIRCam long-wave field). 4.1 MB, so `publish.py` needs no reduced copy.
- **Shows:** the top of the head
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

Euclid and Hubble: see each master's section. Webb:

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 1192 (PI Karl Misselt), from MAST/STScI. Processing: Mind Margins.`

Programme and PI were read from MAST and the file headers on 2026-11-28.

## Not committed

`euclid/src-images/` (6.9 GB) and `hubble-ir/src-images/` (174 MB), and both `out/` folders. `webb/src-images/` (14 GB) and `webb/out/`: the caches, the tuning runs, the comparisons, crops and frames, and the layers (23 MB).
