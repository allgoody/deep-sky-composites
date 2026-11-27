# Southern Ring Nebula (NGC 3132) — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `southern-ring-webb-layers.zip` (113 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public archive exposures with `../../tools/combine_southern_ring.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. Approved by the user on 2026-11-27.

To use it in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `webb-nircam-6-filters.png`

- **Size:** 4723×4399 px, 11.8 MB, at 0.03074″/px. That is the native scale of the NIRCam short-wavelength mosaics; the long-wavelength filters (0.063″/px) were reprojected onto it, bicubic.
- **Frame:** the field, centre and orientation of the published image weic2207b (2.42×2.25′, north 112.0° clockwise from up), at our scale. The published JPG is 4833 px wide at a slightly finer scale. Its stated centre is about 116 px off its real position, so comparisons use an image-matched alignment (`webb/out/pub-align.json`).
- **Data:** James Webb Space Telescope, NIRCam, programme 2733 (PI K. M. Pontoppidan), observation 1, observed 2022-06-03. Read from MAST and the file headers on 2026-11-27. Level-3 mosaics (`i2d`, MJy/sr) from MAST:
  - `jw02733-o001_t001_nircam_clear-f090w_i2d.fits`
  - `jw02733-o001_t001_nircam_clear-f187n_i2d.fits`
  - `jw02733-o001_t001_nircam_clear-f212n_i2d.fits`
  - `jw02733-o001_t001_nircam_clear-f356w_i2d.fits`
  - `jw02733-o001_t001_nircam_f405n-f444w_i2d.fits`
  - `jw02733-o001_t001_nircam_f444w-f470n_i2d.fits`

  Together they are 2.49 GB. Exposure times read from MAST: F090W and F356W 1460 s each, the four narrow filters 2319 s each.
- **Filters and colours** (the line names are as listed on the weic2207b page; the published image gives two filters the same red, ours gives each its own colour):

| Filter | Light | Display colour |
|---|---|---|
| F090W | wide band, 0.90 µm | blue |
| F187N | hydrogen, Paschen-alpha, 1.87 µm | cyan |
| F212N | molecular hydrogen, 2.12 µm | green |
| F356W | wide band, 3.56 µm | yellow |
| F405N | hydrogen, Brackett-alpha, 4.05 µm | orange |
| F470N | molecular hydrogen, 4.70 µm | red |

- **Made with:**
  ```
  python -I tools/fetch_southern_ring.py objects/southern-ring/webb/src-images
  python -I tools/combine_southern_ring.py objects/southern-ring/webb/src-images objects/southern-ring/webb/out --layers
  ```
  Run times:
  - first run: about 4 minutes;
  - `--reuse`: about 1.7 minutes, or 3.4 with `--layers`;
  - `--reuse --preview`: about 10 seconds.
- **Layers:** `webb/out/layers/` (ignored by git; the command above makes them again) holds:
  - one 16-bit grey PNG per filter on the master's pixel grid;
  - a small blurred copy of each, for the local contrast step;
  - `southern-ring-webb-ours-layers.json`, with the colours, levels and finishing steps.

  Checked with `tests/motion/tools/rebuild.py`: the rebuild is exact (no pixel off by more than 1 level out of 255), and the scene-style rebuild is never off by more than 3. The saturated star cores were made one colour inside the layers, so the rebuild needs no extra step.
- **Published image of the same data, for comparison:** ESA/Webb `weic2207b`, "Southern Ring Nebula (NIRCam Image)", released 12 July 2022. Its credit line: "NASA, ESA, CSA, STScI, and the Webb ERO Production Team".
- **How it compares:**
  - The structure matches feature by feature: the blue inner cavity, the textured inner rim, the orange shells, the red outer filaments and rays, the edge-on galaxy and the spikes.
  - Ours is a little warmer and more saturated orange.
  - The stars are white where the published image makes them lavender.
  - The sky is black where the published image lifts it to dark grey-brown, so fewer of the faintest background galaxies show.

## What the script does beyond the Ring Nebula's Webb script

- **Row destripe in all six filters,** long-wavelength ones too. It is made robust: structure above 2.5 × noise is left out of the row median, because next to the bright rim the old version drew dark dashes along rows.
- **Column destripe (F356W):** a vertical band about 110 px wide in the top right. It is measured on empty sky only and followed down the frame in windows.
- **Hot pixels and cosmic-ray remains:**
  - a feature sharp on one detector group (F090W–F212N, or F356W–F470N) and not on the other is removed; a hot pixel shows in all filters of its group, so filters are not compared with each other;
  - only patches of at most 25 px are removed (100 px for long-wavelength filters, whose pixels have 4 times the area);
  - they are filled from their surroundings;
  - nothing is removed within 700 px of the five stars brighter than 1000 MJy/sr, whose spikes break into dotted lines.
- **Saturated star cores:** inside the core of every star above 150 MJy/sr, all six layers get their mean. Each filter's core had been filled from its own rim and came out speckled cyan and orange.
- **Fixed physical white points** per filter (MJy/sr), raised for F090W, F187N and F405N so the inner rim keeps its texture instead of turning white.

## Known defects

- **Faint vertical detector steps** in F187N and F212N:
  - where: along the left edge and at the bottom left, x about 80 to 180, y 3200 to 4399;
  - invisible at normal brightness and just visible at 2.5×;
  - this is the Webb detector-step problem (see `../ring-nebula/README.md`) and was not fixed here.
- **Diffraction spikes:**
  - the very brightest stars' spikes are fainter than in the published image;
  - a long vertical spike from the central star and one from the star at x 1618 cross the frame;
  - both are real parts of the telescope's star image, and the published image has them too.
- **Faint red galaxies:** fewer of the faintest show than in the published image, because the sky is kept black.

## Features worth a camera move

Pixel positions are in the master (x right, y down). Push-ins up to **1.5×** (2560×1440 master pixels to a 3840×2160 frame) are clean and sharp; see `webb/out/pushin-1.5x-*.jpg`. Up to 2× for a brief end of a move, untested here.

| Feature | Centre (x, y) | Notes |
|---|---|---|
| Whole nebula | (2360, 2200) | the outer filaments reach almost to the frame edges; hold the whole frame at about 0.5× |
| Central star | (2371, 2178) | the brightest star, with long spikes, inside the blue cavity; which star of the central pair is the dying one must be checked in the research before the narration says so |
| Blue inner cavity and the textured inner rim | (2361, 2090) | the push-in `pushin-1.5x-centre.jpg`; the rim is brightest in F187N and F405N |
| North rim and the rays above it | (2456, 1408) | `pushin-1.5x-ring-north.jpg`: the orange shell's edge, red filaments and radial rays beyond it |
| Outer shells and filaments, left side | (1039, 1980) | `pushin-1.5x-outer-left.jpg`: concentric shells, the star on the rim at (1618, 2210) |
| Edge-on background galaxy seen through the outer shell | (717, 1797) | a thin yellow streak; good for a slow drift |
| Bright star with six spikes, bottom right | (3947, 3868) | the second-brightest star in the frame, over the faint outer halo |

## Credit line

- **Short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 2733 (PI K. M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA, CSA, STScI, and the Webb ERO Production Team", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27. The wording follows `research/data-terms.md` in the workshop.

## Not committed

`webb/src-images/` (2.49 GB of downloads and the published JPG) and `webb/out/`, which holds:
- the working master;
- the layers;
- the comparisons: `compare-*.jpg`, `detail-*.jpg` and `pushin-*.jpg`;
- the stage-1 cache, `cache-nircam.npz`;
- the scratch diagnostics, starting with `_`.

The scripts download and rebuild all of it.
