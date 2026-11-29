# Westerlund 2 and Gum 29 — our Webb NIRCam colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `westerlund-2-webb-layers.zip` (28 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Status: master approved by the user on 2026-11-29 (strength B of three).** For the star-forming nebulae video, chapter 4: the video shows Westerlund 2 whole on Hubble's heic1509a, then dissolves to this view. The master is 5.3 MB, well under `publish.py`'s 95 MB line. The filter layers are in `webb/out/layers/`: 5 filters, their blurred copies and `westerlund2-webb-ours-layers.json`. The JSON names the master by its build name, `westerlund2-webb-ours.png`, which is byte-identical to the master.

Each filter has one display colour, in wavelength order. All colour comes from adding the exposures. Processing: Mind Margins, 2026-11-29.

## `webb-nircam-5-filters.png`

- **Size:** 2,011 × 2,037 px at 0.0629″/px (2.11′ × 2.14′). This is module B of the NIRCam mosaic: the cluster and the gas walls north-west of it. It is the same field as ESA/Webb's potm2512a.
- **Orientation:** the detector frame turned by 180°. North is 39.1° left of vertical; heic1509a has north 8.8° left, so the two differ by 30.4°. The master is kept in the detector frame so that no corner is lost; the video turns it (see "Lining up with heic1509a").
- **Data:**
  - Telescope and instrument: James Webb Space Telescope, NIRCam, programme 3523 (PI Mario Giuseppe Guarcello), observation 5, target `CL-WESTERLUND-2-NIRCAM`.
  - Observed 2024-07-14. 1,460.2 s per filter, 4 dithers.
  - Products: level-3 mosaics (`i2d`) from MAST, pipeline 3.0.0 (`jwst_1584.pmap`): `jw03523-o005_t001_nircam_clear-f250m_i2d.fits`, `..._clear-f277w_...`, `..._clear-f300m_...`, `..._clear-f335m_...`, `jw03523-o005_t001_nircam_f405n-f444w_i2d.fits`.
  - Programme, PI, date and exposures were read from MAST (TAP service) and the file headers on 2026-11-29.
- **Why only long-wave filters:**
  - The programme has a single NIRCam pointing of the cluster; its observation 3 is a control field, 69′ away. With 4 small dithers, the short-wave mosaics (F115W to F212N, 0.031″/px) keep the detector gaps empty: a cross about 5″ wide in each module, one arm of which runs through the cluster. Nothing in the programme covers those gaps, and filling them would be inventing data.
  - The long-wave detector has no gap inside a module. The cost is resolution: the long-wave pixels are twice the size of the short-wave ones.
- **Filters and colours:**

| Filter | Light | Display colour | Stretch |
|---|---|---|---|
| F250M | 2.50 µm: starlight | blue | soft (faint stars) |
| F277W | 2.77 µm: starlight, the deepest filter | azure | soft |
| F300M | 3.00 µm: starlight, water ice on dust | green | hard (stars only, so they come out white) |
| F335M | 3.35 µm: PAH, carbon molecules on the surfaces of the dust walls | gold (1.00, 0.66, 0.18) | soft |
| F405N | 4.05 µm: Brackett-α, ionised hydrogen | red | medium, black point raised by 12% of its white point (a darker cavity, for depth) |

- **Why these 5 of the 16 filters:**
  - Two starlight filters and F300M give the stars their colours. Hot cluster stars come out white-blue; stars wrapped in dust come out warmer.
  - F335M shows the walls and pillars, and F405N the ionised gas.
  - F466N was tried: it shows the same gas as F405N (it holds the hydrogen line Pfund-β), so it only turned the frame redder. F323N and F410M duplicate F300M and F405N.
- **Made with:**
  1. `python -I tools/combine_westerlund2.py objects/westerlund-2/webb/src-images objects/westerlund-2/webb/out --layers`. It takes 75 s and peaks at 0.9 GB; `--reuse` skips stage 1 and runs in 15 s.
  2. `python -I objects/westerlund-2/tools/align_hubble.py <master> webb/out/westerlund2-webb-ours.json webb/src-images <heic1509a.jpg> webb/out/hubble-align` writes `place.json` and the overlay checks.
  3. `python -I objects/westerlund-2/tools/frames.py <master> webb/out/hubble-align/place.json <heic1509a.jpg> webb/out/review B whole:1005,1018,0.56 cluster15:1150,1450,1.5` writes 3840×2160 frames of the master laid on Hubble.
- **Script:** a copy of the Cosmic Cliffs script with the steps for saturated clusters from `tools/combine_tarantula.py` added: saturated cores found from the weight map and filled from their rim, starlight filters allowed past 1, a range compression that only darkens (radius 20 px, the Tarantula's 40 short-wave px), and lower saturation where that compression is strong. Sky: each filter's darkest 64-px blocks are its black.
- **Layers:**
  - Rebuilt with the JSON's finishing steps, the layers give the master within 0.02% on average (99% of pixels within 1 of 255).
  - The range compression is already applied inside the layers. The master's lower saturation in the cluster's core is not part of the finishing steps; it changes almost nothing.
  - `white` is 3.0, because the starlight layers run past 1.
  - For the video: `prep_layers.py --form webb`.

## Compared with the published images

- **ESA/Webb potm2512a**, "Dwarf stars in a glittering sky" (2025-12-19; credit ESA/Webb, NASA & CSA, V. Almendros-Abad, M. Guarcello, K. Monsch, and the EWOCS team). It is the same data and the same field, with 10 NIRCam filters from 1.15 to 4.1 µm plus MIRI 11 µm.
  - **Matches:** every feature at full size: the cluster, the gas walls with their dark pockets, the bright "streak" pillar, the small globules and rings (`webb/out/review/compare-B-ours-left-potm2512a-right.jpg`).
  - **Differs:** their cavity is blue, from the short-wave filters we could not use; ours is dark and rose-red (ionised hydrogen). Their walls are red-orange; ours are gold (PAH), with the gas red behind them. Theirs has finer stars (0.031″/px).
- **Hubble heic1509a**, the Westerlund 2 image of 2015 (credit NASA, ESA, the Hubble Heritage Team (STScI/AURA), A. Nota (ESA/STScI), and the Westerlund 2 Science Team). The stars match one for one (see below).

## Lining up with heic1509a (for chapter 4)

Hubble's frame comes from its AVM tags: reference pixel (4459.5, 3341.5), reference value (156.02710°, −57.76345°), 0.0500″/px, rotation 8.78°. Our frame comes from the F277W mosaic's WCS. From `webb/out/hubble-align/place.json`:

- The master's centre sits at Hubble pixel **(5510, 1811)** (0-based, x right, y down). Hubble's own centre is (4459, 3341).
- **1.2576 Hubble px per master px.**
- To lie on Hubble, the master is **turned 30.36° clockwise**. Both images have the same handedness, so no flip is needed.
- The master's corners on Hubble: (5066, 68), (7247, 1345), (5953, 3554), (3772, 2277).
- **Check:** the Hubble image resampled onto our pixels correlates with ours at 0.66 on the stars, best at a shift of 4 master px or less (`hubble-align/blend-on-our-pixels.jpg`).
- **What this means for the dissolve:**
  - Our Webb field covers only the upper right of Hubble's view. Gum 29's pillars, in the left half of heic1509a, are not in the NIRCam data.
  - The cluster's core lies at the bottom edge of the Webb field; the densest star field is at master (1200, 2010). In the frames laid on Hubble, the cluster continues across the edge into Hubble's stars without a jump (`webb/out/review/frame-cluster15-B.png`).

## Known defects

- The bright stars' cores are white discs: 0.85% of pixels are white in all three channels, all of them star cores.
- No visible grain at full size: the 8-bit pixel noise is about 1 level in both the cavity and the walls.
- Diffraction spikes of the brightest stars cross the walls as thin lines. They are real light and are left in, as the published images leave them.
- The frame is cut to the rectangle that every filter covers, so no frame edge shows. The pipeline's small edge strip of thin coverage is removed.

## On screen

- **Over Hubble, at the chapter's whole view** (z 0.445 on heic1509a): 0.56 frame px per master px. The master fills 15% of a 4K frame.
- **Push-ins:** up to 1.5 frame px per master px hold well (`webb/out/review/frame-cluster15-B.png`, `frame-walls15-B.png`). Over Hubble that reaches past Hubble's own native scale (1.26).
- **Alone:** a full 4K frame of the master alone needs about 1.9 frame px per master px, beyond the 1.5 limit, so show it laid over Hubble, not as a full frame by itself.
- **Worth a camera move** (master px, x right, y down):
  - the cluster's dense side, about (1,150, 1,800) to (1,200, 2,010), at the bottom edge;
  - the gold PAH walls with their dark pockets, about (1,570, 600);
  - the bright "streak" pillar and its star, about (500, 1,130);
  - the bright star on the walls with long spikes, about (1,730, 380);
  - the small dark globule ring, about (885, 1,250).

## Credit line

`Data: NASA/ESA/CSA James Webb Space Telescope, programme 3523 (PI Mario Giuseppe Guarcello), from MAST/STScI. Processing: Mind Margins.`

Programme and PI were read from MAST and the file headers on 2026-11-29.

## Not committed

`webb/src-images/` (11.7 GB: 16 i2d mosaics and the short-wave `crf` exposures, not used) and `webb/out/`: the cache, the tuning runs, strengths A and C, the review frames and the layers (27 MB).
