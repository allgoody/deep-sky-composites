# NGC 2440 — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `ngc-2440-webb-layers.zip` (42 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public archive exposures with `../../tools/combine_ngc2440.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. Approved by the user on 2026-11-27.

To use it in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `webb-nircam.png`

- **Size:** 3296×3256 px, 0.03075"/px (1.69 × 1.67 arcmin), 6 MB. North 8.9° left of vertical, the orientation of the Hubble image heic0703a, so the lobes lie level. The frame is the largest rectangle that all four mosaics cover with at least 0.3 of their median weight; pixel (1239.5, 1583.5) is RA 7h41m55.36s, Dec −18°12′30.5″, the centre given on the Hubble image's page, at the nebula's centre (the central star itself is not picked out in these filters).
- **Data:** James Webb Space Telescope, NIRCam, programme 4571 (PI Joel H. Kastner), observation 2, observed 2024-10-30. Module B only, 8 dithers, 2,319 s per filter. Level-3 mosaics (`i2d`) from MAST:
  - `jw04571-o002_t002_nircam_f150w2-f164n_i2d.fits`
  - `jw04571-o002_t002_nircam_clear-f212n_i2d.fits`
  - `jw04571-o002_t002_nircam_clear-f356w_i2d.fits`
  - `jw04571-o002_t002_nircam_f405n-f444w_i2d.fits`

  For F164N and F212N, the 32 level-2.5 exposures (`crf`) behind each mosaic were used as well, to match the detectors' sky levels (below). Programme, PI, observation and date read from MAST (TAP) and the file headers on 2026-11-27.
- **Filters and colours** (the same assignment as our Red Spider, from the same programme):

| Filter | Light | Display colour |
|---|---|---|
| F164N | 1.64 µm, ionised iron, [Fe II] | blue |
| F212N | 2.12 µm, molecular hydrogen | azure |
| F356W | 3.56 µm, wide band: hot dust and starlight | orange |
| F405N | 4.05 µm, hydrogen, Brackett-alpha | red |

- **Made with** (run from `composites-lab`):
  1. `python -I tools/fetch_ngc2440.py objects/ngc-2440/webb/src-images` (the 4 mosaics, 1.66 GB, and the Hubble JPG).
  2. `python -I tests/webb-steps/tools/fetch_crf.py objects/ngc-2440/webb/src-images/nircam_<filter>_i2d.fits objects/ngc-2440/webb/src-images/crf-<filter>` for F164N and F212N (3.8 GB each).
  3. `python -I tools/match_webb_bg.py objects/ngc-2440/webb/src-images/nircam_<filter>_i2d.fits objects/ngc-2440/webb/src-images/crf-<filter> objects/ngc-2440/webb/out/src-matched/nircam_<filter>_i2d.fits` for the same two filters (about 3.2 min each).
  4. Copy F356W, F405N and `heic0703a-hubble.jpg` into `objects/ngc-2440/webb/out/src-matched/` unchanged, then `python -I tools/combine_ngc2440.py objects/ngc-2440/webb/out/src-matched objects/ngc-2440/webb/out/run-matched --layers` (about 5 min at full size; `--reuse` skips the reprojection, `--preview` and `--crop x,y,w,h` are for tuning, `COMBINE_DEBUG=1` saves each stretched filter in grey).
- **Layers:** `webb/out/layers/` (not committed; also in `webb/out/run-matched/layers/`, where the build writes them): one 16-bit grey PNG per filter on the master's grid, a blurred copy of each, and `ngc2440-webb-ours-layers.json` with the colours, levels and finishing steps. Rebuilt from the layers, the image matches the master to within 0.002% on average.
- **Published image to compare with:** **none of these Webb data.** No ESA/Webb or NASA image of programme 4571's NGC 2440 observation was found (checked 2026-11-27). The comparison was made with the published **Hubble** image ESA/Hubble `heic0703a`, "Hubble reveals NGC 2440", 13 February 2007 (WFPC2, visible light; credit NASA, ESA, and K. Noll (STScI)), put on our frame from its page's orientation and scale and refined by image matching (correlation 0.85). For colour and cleanliness it was compared with our other Webb composites (the Red Spider, the same programme and filters).

### What is special in this build

- **Frame turned against the mosaics.** The mosaics are turned 73.5° from north. In the Red Spider the frame lay along the mosaic's rows; here the frame follows the Hubble image, so the detectors' row banding (`destripe`) and the step flattening (`flatten`) are done on each mosaic's own grid before the reprojection, not on our frame.
- **Spike of a star outside the field.** A broad straight band (about 70 px across in the short-wavelength mosaics, 35 px in the long-wavelength ones, up to 0.7 MJy/sr in F164N, fading along its length) runs along the mosaics' columns left of the nebula in every filter. It is the diffraction spike of a bright star beyond the field's edge, and is subtracted on each mosaic's grid: a fixed profile across the band times a smoothly varying amount along it.
- **A bright nebula:** white points are fixed in MJy/sr at about the 99th percentile of the nebula (F164N 25, F212N 30, F356W 14, F405N 80), 3 to 16 times the Red Spider's. Range compression for the core as in the Red Spider (strength 1.5, 120 px).
- **Star discs sized in MJy/sr**, not in noise units: F356W is so deep (noise 0.003 MJy/sr) that the Red Spider's rule gave faint stars 80 px discs, which left dark discs on the molecular-hydrogen halo.
- **No column-band removal in F356W** (the Red Spider needed it): with these data it cut a dark streak into the nebula's edge.
- **Sky matching** (`match_webb_bg.py`, its third object): the detectors' sky levels were off by −0.34 to +0.41 MJy/sr (F164N) and −0.26 to +0.32 MJy/sr (F212N). The correction maps show only detector blocks, amplifier stripes and row bands, with no trace of the nebula. No steps show in the 1.5× push-ins.

### Compared with the Hubble image heic0703a

- **The same:** the two lobes, their rims and filaments, the radial spokes round the centre and the knot at the tip of the lower-right lobe match feature by feature.
- **Only in Webb:** a large round halo of molecular hydrogen (F212N) round the whole nebula, with streamers below it, fine streaks pointing away from the centre, and a narrow straight filament running through the central star to the top and the bottom (checked: it is 1.75 MJy/sr in F212N and about 0 in F164N, so it is gas, not a diffraction spike, which would be brightest in F164N).
- **Different:**
  - Colours differ by design: other gases at other wavelengths. The lobes are violet where iron and hydrogen overlap, the centre peach, the halo teal; Hubble's are orange with a blue-white centre.
  - The right lobe is dimmer than in Hubble, as the infrared filters record it.
  - The central star is not visible; the centre is filled with bright hydrogen.

### Features worth a camera move

Pixel positions on the master (x right, y down).

| Feature | Centre (x, y) | Notes |
|---|---|---|
| Central star and the radial spokes | 1240, 1584 | spokes about 600 px across, peach |
| Left lobe and its rim | 250 to 1000, 1500 | rim at the left edge, violet |
| Right lobe | 2040, 1170 | dimmer, blue and violet filaments |
| Knot at the tip of the lower-right lobe | 1870, 2280 | molecular hydrogen wrapped round a red hydrogen knot; the most detailed spot |
| Molecular-hydrogen rim, top left | 590, 910 | a sharp teal edge of the halo |
| Straight filament through the centre | from 1280, 700 to 1166, 2650 | teal, narrow; crosses the core |
| Streamers below the nebula | 1190, 2570 | teal halo gas, faint |
| Bright star with spikes | 2020, 3080 | bottom edge; spikes dotted blue |

**On screen:** the bright lobes are about 2,300 px across, so the nebula can fill the width of a 4K frame (1.17 frame pixels per master pixel; `webb/out/run-matched/frame-4k-width.jpg`). The whole field with the halo fits at 0.66× (`frame-4k-whole.jpg`). **Largest push-in:** 1.5× (2560×1440 master pixels in a 3840×2160 frame) holds well on the centre, the lobes and the halo; up to 2× is possible, slightly soft.

### Known defects

- The brightest star (2020, 3080) has dotted blue spikes; noticeable in a push-in on that corner.
- Very faint broad bands along the detector rows remain in F164N and F212N, below the sky floor: invisible in the master, seen only at an extreme stretch of one filter.
- A faint trace of the subtracted spike remains along its edges at the top left, below visibility in the master.
- The top-left and bottom-right corners lie where fewer dithers overlap, and are slightly noisier.

## Credit line

- **Short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 4571 (PI J. H. Kastner), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The Hubble image used for comparison, heic0703a, has its own credit (NASA, ESA, and K. Noll (STScI)); it applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27. The wording follows `research/data-terms.md` in the workshop.

## Other files, not committed

In `webb/out/` (ignored by git):
- `run-orig/`: builds from the unmatched mosaics (the first trial frames and the baseline).
- `correction-f164n.png`, `correction-f212n.png`: the sky-matching corrections.
- `match-f164n.log`, `match-f212n.log` and `match-report/`: the fitted levels.
- In `run-matched/`: the comparison with Hubble, the full-resolution details, the 1.5× push-in frames and the two 4K frames.

`webb/src-images/` holds the downloads, 8.6 GB in all; the fetch scripts download them again if they are missing.
