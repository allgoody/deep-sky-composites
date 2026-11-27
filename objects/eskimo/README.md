# Lion Nebula (NGC 2392, formerly called the Eskimo Nebula) — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `eskimo-webb-layers.zip` (49 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public archive exposures with `../../tools/combine_eskimo.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. Approved by the user on 2026-11-27.

To use it in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `webb-nircam-6-filters.png`

- **Size:** 3455×3455 px, 4.0 MB, at 0.03074″/px. That is the native scale of the NIRCam short-wavelength mosaics; the long-wavelength filters (0.063″/px) were reprojected onto it, bicubic.
- **Frame:** the field, centre and orientation of the published image weic2616a (1.77×1.77′, centre RA 7 29 10.81, Dec +20 54 43.72, north 170° left of vertical), at our scale. The published JPG is 3505 px wide at a slightly finer scale. Comparisons use an image-matched alignment (`webb/out/pub-align.json`). The orientation was checked by correlating with the published image (0.975 against 0.962 for the opposite sign).
- **Size of the nebula, measured in F115W (radial profile from the central star):**
  - the bright inner bubble: about 540 px across (16.6″);
  - the whole nebula, to where the outer shell fades into the sky: about 1,700 px across (52″). The survey's "1,550 px disc" is this whole nebula, not the inner bubble;
  - the frame around it is empty sky with background galaxies.
- **Data:** James Webb Space Telescope, NIRCam, programme 9548 (PI Macarena Garcia Marin), observation 2, target name "Double-Shell-PN", observed 2025-11-19, module B, 6 dithers. Read from MAST TAP and the file headers on 2026-11-27. Level-3 mosaics (`i2d`, MJy/sr) from MAST:
  - `jw09548-o002_t001_nircam_clear-f115w_i2d.fits`
  - `jw09548-o002_t001_nircam_clear-f187n_i2d.fits`
  - `jw09548-o002_t001_nircam_clear-f212n_i2d.fits`
  - `jw09548-o002_t001_nircam_clear-f335m_i2d.fits`
  - `jw09548-o002_t001_nircam_clear-f444w_i2d.fits`
  - `jw09548-o002_t001_nircam_f444w-f470n_i2d.fits`

  Together they are 2.21 GB. Exposure time from MAST: 1546 s per filter. The short-wavelength mosaics were corrected with `tools/match_webb_bg.py` from their 24 level-2.5 exposures each (`crf`, 2.8 GB per filter, 8.5 GB in all).
- **Filters and colours** (the published image uses four of these NIRCam filters plus MIRI F1000W in red; ours has no MIRI):

| Filter | Light | Display colour |
|---|---|---|
| F115W | wide band, 1.15 µm | blue |
| F187N | hydrogen, Paschen-alpha, 1.87 µm | cyan |
| F212N | molecular hydrogen, 2.12 µm | green |
| F335M | medium band, 3.35 µm (the weic2616a page lists it as PAH) | yellow |
| F444W | wide band, 4.44 µm | orange |
| F470N | molecular hydrogen, 4.70 µm | red |

- **Made with** (from `composites-lab`):
  ```
  python -I tools/fetch_eskimo.py objects/eskimo/webb/src-images
  python -I tests/webb-steps/tools/fetch_crf.py objects/eskimo/webb/src-images/nircam_f115w_i2d.fits objects/eskimo/webb/src-images/crf-f115w
  (the same for f187n and f212n)
  python -I tools/match_webb_bg.py objects/eskimo/webb/src-images/nircam_f115w_i2d.fits objects/eskimo/webb/src-images/crf-f115w objects/eskimo/webb/src-images/matched/nircam_f115w_i2d.fits
  (the same for f187n and f212n)
  ```
  Then `webb/src-images/composite-src/` holds the three matched short-wavelength mosaics, the three original long-wavelength ones and `weic2616a-published.jpg`, and:
  ```
  python -I tools/combine_eskimo.py objects/eskimo/webb/src-images/composite-src objects/eskimo/webb/out --layers
  ```
  Run times:
  - `fetch_crf.py`: about 10 minutes per filter;
  - `match_webb_bg.py`: about 2 minutes per filter;
  - first combine run: about 4 to 6 minutes;
  - `--reuse`: about 4.3 minutes (with or without `--layers`);
  - `--reuse --preview`: about 15 seconds.
- **Layers:** `webb/out/layers/` (ignored by git; the command above makes them again) holds:
  - one 16-bit grey PNG per filter on the master's pixel grid;
  - a small blurred copy of each, for the local contrast step;
  - `eskimo-webb-ours-layers.json`, with the colours, levels and finishing steps.

  Checked with `tests/motion/tools/rebuild.py`: the exact rebuild is never more than 1 level out of 255 off (0.17 % of pixels), and the scene-style rebuild never more than 2.
- **Published image of the same data, for comparison:** ESA/Webb `weic2616a`, "Lion Nebula (NIRCam + MIRI image)", released 10 August 2026. Its credit line: "NASA, ESA, CSA, STScI. Image Processing: A. Pagan (STScI)."
- **How it compares:**
  - The structure matches feature by feature: the inner bubble of overlapping filaments, the dark cavity round the star, the comet-shaped knots in the outer shell, the radial streaks of the shell, the background galaxies and the spiral galaxy below the nebula.
  - The outer shell is lavender-blue in both.
  - Our inner bubble is white-blue where the published one is pink. The published red is MIRI 10 µm, which this data set does not have; in the NIRCam filters the bubble is bright in all six alike.
  - Our spiral galaxy is fainter, and the field stars are white, not pink.

## What the script does beyond the Southern Ring's

- **Frame turned about 90° from the detectors:** in the published orientation the read-noise bands run almost vertically, 1.15° off vertical (measured on F187N, F115W and F470N). The destripe runs along that angle: the frame is turned, the band model is found along rows, and only the model is turned back (`turned`, `destripe_turned`). The data themselves are never resampled.
- **Streaks of spikes from stars outside the field:** long straight lines cross the sky in all six filters, at Webb's diffraction-spike angles (−29°, 31° and 91° here, 60° apart). For each angle the line is the median along it over 400 px windows, against the sky over a 301 px width (a streak is about 60 px wide with wings), with cubic turning. It is taken away only on empty sky, and not within 150 px of a bright star of the field, so the field stars keep their own spikes.
- **Faint background galaxies:** a fixed lift (`FOOT`) of faint compact light in F335M and F444W, on empty sky only, measured against a 61 px median of the surroundings. Without it the sky is black but most galaxies and the spiral galaxy vanish. A plain lift turned the faint outer halo into an orange ring, and the same lift on the nebula made its texture blotchy.
- **Stretches:** F115W and F187N have a soft stretch (softening 0.025), so the outer shell comes up blue-cyan. The warm filters have harder stretches (0.15 to 0.20), so they colour only the bright parts and the knots. F470N is softer (0.07) and gives the shell its lavender. White points are physical (MJy/sr), from the inner bubble's rim, with headroom on F115W and F187N so the rim keeps its filaments.
- **The central star:**
  - its saturated core (a hole of about 7 px) is filled from its rim;
  - all six layers get their mean inside the core, so it is one colour;
  - its spikes are real and are kept.

  It needed no glow removal, because it sits inside the nebula, where the glow step does not run.

## Known defects

- **Faint vertical striations** in the empty sky, left over from the read-noise bands. They are visible only at 3× brightness, not at normal brightness or in the 1.5× frames.
- **Coloured speckles round the central star:** each filter's star image has a different size, so its speckle ring shows in cyan and orange at full size. The published image has the same effect in its own colours.
- **The very faint outer halo:** beyond the shell, at the left, faint red F470N tendrils and a dark red-brown tint. This is real light in the long-wavelength filters, kept as it is.
- **Softness at 2×:** the bubble is visibly soft in `pushin-2x-bubble.jpg`.

## Features worth a camera move

Pixel positions are in the master (x right, y down). Push-ins up to **1.5×** (2560×1440 master pixels to a 3840×2160 frame) are clean and sharp; see `webb/out/pushin-1.5x-*.jpg`. 2× is soft; use it only as the brief end of a move.

| Feature | Centre (x, y) | Notes |
|---|---|---|
| Whole nebula | (1715, 1686) | about 1,700 px across: at 1.11× (`whole-1.11x.jpg`, the full frame width) it fills about 88 % of the frame height; it fills the height at about 1.27× |
| Central star | (1715, 1686) | inside the dark cavity, with long spikes |
| Inner bubble, overlapping filaments | (1715, 1686) | about 540 px across: `pushin-1.5x-centre.jpg` shows it about 810 px tall |
| North part of the shell, comet-shaped knots and radial streaks | (1727, 1244) | `pushin-1.5x-shell-north.jpg`; the knots' tails point away from the star |
| South part of the shell | (1727, 2142) | `pushin-1.5x-shell-south.jpg` |
| Spiral galaxy below the nebula | (1684, 2757) | a face-on background spiral; good for a slow drift |
| Bright star with spikes, top left | (241, 357) | the brightest field star |
| Pair of stars, right | (3367, 2554) | |

## Credit line

- **Short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 9548 (PI M. Garcia Marin), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA, CSA, STScI. Image Processing: A. Pagan (STScI)", applies only to that picture, not to this composite.

Programme number and PI were read from MAST (TAP, `proposal_pi` "Garcia Marin, Macarena") and from the file header (`PI_NAME`) on 2026-11-27. The wording follows `research/data-terms.md` in the workshop.

## Not committed

`webb/src-images/` (2.21 GB of mosaics, 8.5 GB of `crf` exposures, the matched mosaics and the published JPG) and `webb/out/`, which holds:
- the working master;
- the layers;
- the comparisons: `compare-*.jpg`, `detail-*.jpg`, `whole-*.jpg` and `pushin-*.jpg`;
- the stage-1 cache, `cache-nircam.npz`;
- the fit reports of `match_webb_bg.py` (`match-report/`);
- the scratch diagnostics, starting with `_`.

The scripts download and rebuild all of it.
