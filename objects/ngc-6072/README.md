# NGC 6072 — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `ngc-6072-webb-layers.zip` (126 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public archive exposures with `../../tools/combine_ngc6072.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. Approved by the user on 2026-11-27.

To use it in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `webb-nircam-6-filters.png`

- **Size:** 4323×4495 px, 15.9 MB, at 0.031227″/px. That is the native scale of these NIRCam short-wavelength mosaics, read from the F070W header. It is not the 0.03074″ of the Southern Ring's mosaics. The long-wavelength filters (0.0629″/px) were reprojected onto it, bicubic.
- **Frame:** the field, centre and orientation of the published image weic2514a (2.25×2.40′, centre RA 16 12 58.71, Dec −36 13 50.24, north 91.0° clockwise from up), at our scale. The bottom 110 rows are cut off: no filter covers a notch there (x 2252–2413). The published image lines up with ours to within about 5 px (`webb/out/pub-align.json`).
- **Orientation:** north points right (91° clockwise from up), so east is up.
- **Data:** James Webb Space Telescope, NIRCam, programme 6554 (PI Macarena Garcia Marin), observation 1, target PN-CTR, observed 2024-07-29. Read from MAST (TAP) and the file headers on 2026-11-27. Level-3 mosaics (`i2d`, MJy/sr) from MAST:
  - `jw06554-o001_t025_nircam_clear-f070w_i2d.fits`
  - `jw06554-o001_t025_nircam_clear-f187n_i2d.fits`
  - `jw06554-o001_t025_nircam_clear-f212n_i2d.fits`
  - `jw06554-o001_t025_nircam_clear-f356w_i2d.fits`
  - `jw06554-o001_t025_nircam_f405n-f444w_i2d.fits`
  - `jw06554-o001_t025_nircam_f444w-f470n_i2d.fits`

  Together they are 5.98 GB. Exposure times read from MAST: F070W and F356W 1181 s each, the four narrow filters 2362 s each. The mosaics cover both NIRCam modules; the nebula and our whole frame lie on module A.
- **Detector steps:** fixed in the three short-wavelength mosaics before the composite, with `../../tools/match_webb_bg_ngc6072.py`. That is a copy of `match_webb_bg.py` that fits only the 20 module-A inputs of the 40, from their level-2.5 exposures (`crf`, 2.35 GB per filter, 7.1 GB in all). It ran 4 rounds in about 2 minutes per filter; the last update per round was 0.002 to 0.008 MJy/sr.
- **Filters and colours** (the colours are as listed on the weic2514a page, which gives each filter its own; the line names for F212N, F405N and F470N are the page's):

| Filter | Light | Display colour |
|---|---|---|
| F070W | wide band, 0.70 µm | blue |
| F187N | hydrogen, Paschen-alpha, 1.87 µm | cyan |
| F212N | molecular hydrogen, 2.12 µm | green |
| F356W | wide band, 3.56 µm | yellow |
| F405N | hydrogen, Brackett-alpha, 4.05 µm | orange |
| F470N | molecular hydrogen, 4.70 µm | red |

- **Made with:**
  ```
  python -I tools/fetch_ngc6072.py objects/ngc-6072/webb/src-images
  # the level-2.5 inputs on module A, then the step fix, for f070w, f187n and f212n:
  python -I tools/fetch_crf_ngc6072.py objects/ngc-6072/webb/src-images/nircam_f070w_i2d.fits objects/ngc-6072/webb/src-images/crf-f070w --only nrca --workers 4
  python -I tools/match_webb_bg_ngc6072.py objects/ngc-6072/webb/src-images/nircam_f070w_i2d.fits objects/ngc-6072/webb/src-images/crf-f070w objects/ngc-6072/webb/src-images/matched/nircam_f070w_i2d.fits --only nrca --report objects/ngc-6072/webb/out/match-report
  python -I tools/combine_ngc6072.py objects/ngc-6072/webb/src-images objects/ngc-6072/webb/out --sw-dir objects/ngc-6072/webb/src-images/matched --layers
  ```
  Run times:
  - first run: about 6 minutes;
  - `--reuse --layers`: about 4 minutes;
  - `--reuse --preview`: about 13 seconds.
- **Layers:** `webb/out/layers/` (ignored by git; the commands above make them again) holds:
  - one 16-bit grey PNG per filter on the master's pixel grid;
  - a small blurred copy of each, for the local contrast step;
  - `ngc6072-webb-ours-layers.json`, with the colours, levels and finishing steps.

  Checked with `tests/motion/tools/rebuild.py`: the rebuild is exact (no pixel off by more than 1 level out of 255, 0.33 % off by 1), and the scene-style rebuild is never off by more than 3.
- **Published image of the same data, for comparison:** ESA/Webb `weic2514a`, "NGC 6072 (NIRCam image)", released 30 July 2025. Its credit line: "NASA, ESA, CSA, STScI".
- **How it compares:**
  - The structure matches feature by feature: the blue-white central region, the textured shells, the outflows at several angles, the bright ridge on the right edge of the central region, the background galaxies and the spikes of the bright star at top left.
  - In the published image the blue fills the whole central region. In ours it is strongest in the inner cavity, and the rest of the centre is blue-white with orange threads.
  - Ours is slightly deeper red in the outermost shells, where the published image is amber.
  - The sky is black where the published image lifts it to dark navy.

## What the script does beyond the Southern Ring's

- **Its own frame and pixel scale,** read from this programme's header (0.031227″/px).
- **`--sw-dir`:** reads the short-wavelength mosaics from the folder of step-corrected copies and the long-wavelength ones from the downloads.
- **Bottom cut:** the last 110 rows are left out of every filter and of the published image's comparison crop. The mosaics leave an uncovered notch there that cut into the nebula.
- **A hit in one filter near the brightest stars:** speck removal stays off within 700 px of the brightest stars (spikes break into dots there), with one exception. A small patch that is sharp in one filter and in no other is removed even there. A spike is sharp in several filters. This removed a 5,400 MJy/sr hit in F470N beside the bright star at top left, which had shown as a red square.
- **White points** (MJy/sr) set near the 99.5th percentile of the central 1000 px, and F470N higher still, so the centre is not white and the blue of F070W and F187N shows there.

## Known defects

- **Uncovered corner:** a 268×230 px block in the bottom-left corner (x 0–267, y 4265–4494) has no long-wavelength data and is black. It lies on black sky.
- **Tiny green dots** on the sky: a few faint sources that show only in F212N. They are not visible at 1.5×.
- **Bright star at top left (507, 103):** cyan-white core and spikes, as in the published image; its long spikes are fainter than the published image's.
- **Detector steps:** none visible after the fix, even at 3× brightness. Before the fix they did not show in the composite either, because the destripe and flatten steps hid them; the fix removes the banding at the source.

## Features worth a camera move

Pixel positions are in the master (x right, y down). Push-ins up to **1.5×** (2560×1440 master pixels to a 3840×2160 frame) are clean and sharp; see `webb/out/pushin-1.5x-*.jpg`. Up to 2× for a brief end of a move, untested here.

| Feature | Centre (x, y) | Notes |
|---|---|---|
| Whole nebula | (2160, 2250) | the outflows reach the top and bottom edges; hold the whole frame at about 0.5× |
| Blue inner cavity in the blue-white centre | (2032, 2248) | `pushin-1.5x-centre.jpg`. Which star is the central star must be checked in the research before the narration says so. |
| Bright ridge on the right edge of the central region | (2680, 2877) | `pushin-1.5x-ridge-right.jpg`: a sharp curved edge, with the dark gap and red filaments beyond it |
| Left wing | (1080, 2472) | `pushin-1.5x-wing-left.jpg`: the orange wing pointing left, with the red outflows above it |
| Outflow to the top | (2160, 764) | `pushin-1.5x-outflow-top.jpg`: red filamentary outflow, galaxies seen through it |
| Bright star with eight spikes, top left | (507, 103) | at the frame edge: keep the frame from cutting the star in half |

## Credit line

- **Short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 6554 (PI M. Garcia Marin), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA, CSA, STScI", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27 (PI listed there as "Garcia Marin, Macarena"). The wording follows `research/data-terms.md` in the workshop.

## Not committed

`webb/src-images/` (5.98 GB of mosaics, 7.1 GB of `crf` inputs in `crf-<filter>/`, 4.9 GB of corrected mosaics in `matched/`, and the published JPG) and `webb/out/`, which holds:
- the working master;
- the layers;
- the comparisons: `compare-*.jpg`, `detail-*.jpg` and `pushin-*.jpg`;
- the step-fix logs and reports, `match-*.log` and `match-report/`;
- the stage-1 cache, `cache-nircam.npz`;
- the scratch diagnostics, starting with `_` (the uncorrected build `_original-ours.png` and its cache, the before-and-after step checks `_x3-*.jpg`).

The scripts download and rebuild all of it.
