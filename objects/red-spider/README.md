# Red Spider Nebula (NGC 6537) — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `red-spider-webb-layers.zip` (135 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public archive exposures with `../../tools/combine_red_spider.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. Approved by the user on 2026-11-27.

To use it in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `webb-nircam.png`

- **Size:** 4671×4752 px, 0.03075"/px (2.39 × 2.44 arcmin), 32 MB. Built on the frame of the published image potm2510a (centre RA 18h05m13.45s, Dec −19°50′30.38″, north 88.1° left of vertical), with a 70 px strip cut from the right edge, where the mosaics do not cover the frame.
- **Data:** James Webb Space Telescope, NIRCam, programme 4571 (PI Joel H. Kastner), observation 1, observed 2024-08-17. Module B only, 8 dithers, 2,319 s per filter. Level-3 mosaics (`i2d`) from MAST:
  - `jw04571-o001_t001_nircam_f150w2-f164n_i2d.fits`
  - `jw04571-o001_t001_nircam_clear-f212n_i2d.fits`
  - `jw04571-o001_t001_nircam_clear-f356w_i2d.fits`
  - `jw04571-o001_t001_nircam_f405n-f444w_i2d.fits`

  For F164N and F212N, the 32 level-2.5 exposures (`crf`) behind each mosaic were used as well, to match the detectors' sky levels (below). Programme, PI and date read from MAST and the file headers on 2026-11-27.
- **Filters and colours** (the same assignment as the published image):

| Filter | Light | Display colour |
|---|---|---|
| F164N | 1.64 µm, ionised iron, [Fe II] | blue |
| F212N | 2.12 µm, molecular hydrogen | azure |
| F356W | 3.56 µm, wide band: hot dust and starlight | orange |
| F405N | 4.05 µm, hydrogen, Brackett-alpha | red |

- **Made with** (run from `composites-lab`):
  1. `python -I tools/fetch_red_spider.py objects/red-spider/webb/src-images` (the 4 mosaics, 1.66 GB, and the published JPG).
  2. `python -I tests/webb-steps/tools/fetch_crf.py objects/red-spider/webb/src-images/nircam_<filter>_i2d.fits objects/red-spider/webb/src-images/crf-<filter>` for F164N and F212N (3.8 GB each).
  3. `python -I tools/match_webb_bg.py objects/red-spider/webb/src-images/nircam_<filter>_i2d.fits objects/red-spider/webb/src-images/crf-<filter> objects/red-spider/webb/out/src-matched/nircam_<filter>_i2d.fits` for the same two filters (about 2.7 min each). This takes out each detector exposure's sky level and read-noise bands; see `tests/webb-steps/README.md`.
  4. Copy F356W, F405N and `potm2510a-published.jpg` into `objects/red-spider/webb/out/src-matched/` unchanged, then `python -I tools/combine_red_spider.py objects/red-spider/webb/out/src-matched objects/red-spider/webb/out/run-matched --layers` (about 18 min at full size; `--reuse` skips the reprojection, `--preview` and `--crop x,y,w,h` are for tuning).
- **Layers:** `webb/out/layers/` (not committed; also in `webb/out/run-matched/layers/`, where the build writes them): one 16-bit grey PNG per filter on the master's grid, a blurred copy of each, and `red-spider-webb-ours-layers.json` with the colours, levels and finishing steps. Rebuilt from the layers, the image matches the master to within 0.09% on average.
- **Published image of the same data, for comparison:** ESA/Webb Picture of the Month `potm2510a`, "The Red Spider Nebula, caught by Webb", 28 October 2025.

### What is special in this build

- **Crowded star field.** The nebula lies towards the bulge of the Milky Way, so thousands of stars fill the frame. Inside a small disc round each star (found in F356W, not on the bright inner nebula), each filter is split into the gas behind the star (a 41 px median, 121 px for bright stars) and the star's light above it. The gas gets the soft stretch the faint lobes need. The starlight gets a harder stretch with one white point (150 MJy/sr) in every filter, so a star's colour follows its brightness in each filter. Both are added back into that filter's one layer. Nothing is removed and no colour is invented.
- **Range compression** for the core, which is 10 to 100 times brighter than the lobes in every filter: brightness divided by a 120 px blurred copy, the same factor for every filter. It is applied inside the layers.
- **White points** are fixed in MJy/sr (F164N 8, F212N 8, F356W 18, F405N 5). The 99.8th percentiles are set by the stars (287 to 574 MJy/sr), and with those only the core showed.
- **Sky matching** (`match_webb_bg.py`, its second object after the Ring Nebula): the detectors' sky levels were off by up to ±0.47 MJy/sr, about twice the pixel noise. The correction maps show only detector blocks, amplifier stripes and row bands, with no trace of the nebula. No steps show in the 1.5× push-ins.

### Compared with potm2510a

- **The same:** the lobes, the ribs and the S-shaped arc match feature by feature; the field and orientation match within a few pixels.
- **Different:**
  - Our centre keeps more of the inner bubble's structure, but is redder where the published one is a white-yellow core.
  - Bright stars are pinkish-white with a soft halo; the published ones are crisp, with thin blue and orange spikes.
  - Faint stars are a little sparser.
  - Our lobe gas is a little brighter.

### Features worth a camera move

Pixel positions on the master (x right, y down).

| Feature | Centre (x, y) | Notes |
|---|---|---|
| Central star and the inner bubble | 2496, 2217 | bubble about 400 px across; hydrogen glow brightest at 2498, 2244 |
| Ribs of gas to the right (red, F405N) | 3320, 2230 | ripples in the hydrogen, outlined by blue iron and molecular hydrogen |
| Ribs of gas to the left | 1565, 2140 | the same, fainter |
| S-shaped arc through the centre | from about 2510, 1430 to 2130, 3330 | violet: iron and hydrogen together |
| Upper-right lobe (blue, F212N and F164N) | 3790, 1330 | runs off the top-right edge of the frame |
| Lower-left lobe | 850, 3560 | runs off the bottom-left edge of the frame |
| Bright star with diffraction spikes | 735, 1570 | on empty sky |

**Largest push-in:** 1.5× (2560×1440 master pixels in a 3840×2160 frame) holds well. Up to 2× is possible, slightly soft. The whole object fits a 4K frame at 0.45× of the master (`webb/out/run-matched/frame-4k-whole.jpg`). The lobes reach the frame edges, so the whole nebula cannot be shown with sky round it.

### Known defects

- Bright stars are softer and pinker than in the published image (above); this shows most in a push-in on a star-rich patch.
- One tiny dark dot just right of the central star (about 2785, 2207), and one orange speck near the bottom-left corner (about 160, 4680; probably a hot pixel in one filter).
- The frame edges are slightly noisier where fewer dithers overlap, as in the published image.

## Credit line

- **Short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 4571 (PI J. H. Kastner), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "ESA/Webb, NASA & CSA, J. H. Kastner (Rochester Institute of Technology)", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27. The wording follows `research/data-terms.md` in the workshop.

## Other files, not committed

In `webb/out/` (ignored by git):
- `run-orig/`: a first build from the unmatched mosaics.
- `correction-maps.png`: the sky-matching correction for F164N and F212N.
- `match.log` and `match-report/`: the fitted levels.
- In `run-matched/`: the comparison strip, the full-resolution details, and the 1.5× push-in frames.

`webb/src-images/` holds the downloads, 9.2 GB in all; the fetch scripts download them again if they are missing.
