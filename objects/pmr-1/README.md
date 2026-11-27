# PMR 1 ("Exposed Cranium Nebula"): our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `pmr-1-webb-layers.zip` (94 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public Webb exposures with `tools/combine_pmr1.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. The user approved the look on 2026-11-27.

Object 11 of the planetary nebulae video (`long/02-planetary-nebulae/`). To use it in an episode, copy the PNG (and the layers, if the image is built on screen) into the episode's `src-images/`, and put the details below into the research sheet and `description.md`.

## `webb-nircam.png`

- **Size:** 4330×4537 px, 0.0309"/px (2.23′ × 2.34′). 19.4 MB.
- **Frame and orientation:** the frame of the published image: centre RA 9h 28m 41.28s, Dec −49° 36′ 38.46″ at the image centre; north 56.6° clockwise from straight up (all from the published image's page, read 2026-11-27). Ours and the published image line up to within about 10 px.
- **Data:** James Webb Space Telescope, NIRCam, module B, programme 9224 (PI Macarena Garcia Marin), observation 2, observed 2025-03-30. Target name in MAST: "Planetary-Nebula-Center". Read from MAST (TAP service) on 2026-11-27.
  - Level-3 mosaics (`i2d`), 1.48 GB: `jw09224-o002_t001_nircam_clear-f150w_i2d.fits`, `..._clear-f187n_i2d.fits`, `..._clear-f444w_i2d.fits`, `..._f444w-f470n_i2d.fits`.
  - For F150W and F187N also the 24 level-2.5 exposures (`crf`) behind each mosaic (6 dithers × 4 detectors, 2.8 GB per filter), used to match the detectors' sky levels (below).
  - The same programme also has MIRI images (F1000W, F1130W, F1280W, F1800W, observation 1); not used.
- **Filters and colours** (the same assignment as the published image):

| Filter | Exposure | Light | Display colour (RGB) | Level |
|---|---|---|---|---|
| F150W | 644 s | 1.50 µm, starlight (wide band) | blue (0.08, 0.25, 1.00) | 0.70 |
| F187N | 5025 s | 1.87 µm, ionised hydrogen, Paschen-alpha: the outer bubble | pale cyan (0.38, 0.85, 1.00) | 0.55 |
| F444W | 644 s | 4.44 µm, warm gas and dust (wide band; contains the 4.7 µm line too) | orange (1.00, 0.65, 0.12) | 0.75 |
| F470N | 5025 s | 4.70 µm, molecular hydrogen: the inner clouds | red (1.00, 0.15, 0.05) | 0.40 |

- **Published image of the same data, for comparison:** ESA/Webb `weic2605c` (released 25 February 2026), 4330×4537 px. Its page lists the same four filters: 1.5 µm blue, Paschen-alpha 1.87 µm green, 4.44 µm orange, molecular hydrogen 4.7 µm red.

### Made with

Run from `objects/pmr-1`:

1. `python -I tools/fetch_pmr1.py webb/src-images` (the 4 mosaics and the published JPG).
2. For F150W and F187N: `python -I ../../tests/webb-steps/tools/fetch_crf.py webb/src-images/nircam_<filter>_i2d.fits webb/src-images/crf-<filter>`, then `python -I ../../tools/match_webb_bg.py webb/src-images/nircam_<filter>_i2d.fits webb/src-images/crf-<filter> webb/out/src-matched/nircam_<filter>_i2d.fits --report webb/out/report`. About 2 minutes and 5 GB of memory per filter.
3. Copy F444W, F470N and `weic2605c-published.jpg` into `webb/out/src-matched/` unchanged.
4. `python -I tools/combine_pmr1.py webb/out/src-matched webb/out --layers` (about 3 minutes; `--reuse` about 2, `--reuse --preview` a few seconds), then copy `webb/out/pmr1-webb-ours.png` to `webb-nircam.png`.
5. Comparisons: `python -I tools/crops_pmr1.py webb/out/pmr1-webb-ours.png webb/src-images/weic2605c-published.jpg webb/out/compare --push`.

`tools/fit_pmr1.py` (copy of `../../tools/fit_webb.py`) gave the starting palette. Its fit was degenerate, but it pointed to a pale cyan for F187N and a gentler blue.

### How it was made

`combine_pmr1.py` is a copy of `../../tools/combine_webb.py` (Ring Nebula). What changed:

- **Sky matching** (`match_webb_bg.py`) on both short-wavelength filters. F150W had strong row banding and detector blocks. The fitted exposure levels were up to ±0.05 MJy/sr in F150W and ±0.29 MJy/sr in F187N, and the correction maps show only detector shapes (amplifier stripes, detector blocks, rows), nothing of the nebula. Bands that all 6 dithers share are not removed by it (the method cannot tell them from the sky); the existing `destripe` step takes them out.
- **Empty sky** for `flatten` and the star-glow removal is judged in F470N *and* F187N, because the bubble is bright in F187N but faint at 4.7 µm.
- **Sharper stars at 4.4 and 4.7 µm** (`sharpen_stars`, new). There the stars are about twice as wide as at 1.5 µm, so every star came out as a fat white disc with an orange rim. For each star (a peak 10 times the noise in F150W), its light in F444W and F470N is taken out (the excess over a ~27 px median, inside a disc of 6–30 px by brightness) and the same amount is put back in the shape of its F150W image. Each star keeps its own brightness in every filter, so its colour still comes from the data; only the long-wavelength blur of its image is replaced. 6,429 stars.
- **Smoothing:** only F150W (3 px on faint areas). F444W is also a 644 s exposure, but its noise is low (0.011 MJy/sr), and smoothing it lost the fine filaments of the inner clouds. F187N needs none.
- **Saturation 1.6** (the Ring Nebula needed 2.6).

## Layers for the video: `webb/out/layers/` (not committed)

Each filter as a 16-bit grey PNG on the master's pixel grid, `pmr1-webb-ours-<filter>.png`, with a reduced blurred copy (`-blur.png`) for the local-contrast step, and `pmr1-webb-ours-layers.json` with each layer's colour, level and the finishing steps (local contrast 0.35, saturation 1.6, soft shoulder at 0.8).

- Layer × colour × level, summed, then the finishing steps in the JSON, rebuild the master: mean difference 0.09%, at most 1 level in 255 (checked 2026-11-27).
- To show one gas alone, show its layer in its colour: F187N is the hydrogen bubble, F470N the molecular hydrogen clouds inside.
- To regenerate the layers, run step 4 above.

## Known defects

- **A long diffraction spike** runs from the bright star at (2950, 2160) to the upper right edge of the frame. It is real light (it is in all four filters) but much stronger than in the published image, because our F150W stretch is deeper. In a slow zoom across the upper right of the nebula it is the most visible difference. The user approved the look with it on 2026-11-27.
- The brightest star's core is more burnt out than in the published image.
- Our sky is deeper black and our stretch deeper overall, so a faint outer halo shows just outside the bubble at the lower left, with a gap in it around (650, 3000). It is in the F444W data, not an artefact.
- Very faint read-noise bands may remain on empty sky; they do not show at a 1.5× push-in.

## Features worth a camera move

Pixel positions in the master, (x, y) from the top left. Push-ins up to 1.5× (Lanczos) hold up at full quality; checked at the centre, the left rim and the top.

| Feature | Position | Note |
|---|---|---|
| The whole nebula: cyan hydrogen bubble around orange molecular clouds | (2100, 2460) | the bubble spans about x 760–3440, y 960–3960 (2,700 × 3,000 px). Taller than wide: to hold it whole in a 16:9 frame the master is shown at about 0.7×, with sky at the sides |
| Dark lane down the middle between the two cloud masses (the "brain" look) | (2150, 2300) | vertical, from about y 1500 to 3100 |
| Left rim of the bubble: bright streaky filaments, the sharpest part of the shell | (1050, 1750) | best 1.5× push-in |
| Bottom of the bubble: thin cyan arcs inside the shell, edge-on background galaxy just outside | (1745, 3835), galaxy (1655, 3945) | |
| Orange cloud knots, left mass | (1440, 2380) | fine filaments at 1.5× |
| Orange cloud knots, right mass | (2450, 2800) | |
| Bright star with spikes, on the right edge of the clouds | (2950, 2160) | the long spike starts here (see Known defects) |
| Galaxy at the top of the bubble | (2100, 1020) | |
| Background galaxies above the nebula (a large elliptical and a small spiral) | (2270, 285) and (2830, 720) | |
| Small red patches (bright only at 4.7 µm) | (2025, 690), (525, 2645) | |

## Credit line

- **Short:** `Data: NASA/ESA/CSA James Webb Space Telescope, programme 9224 (PI M. Garcia Marin), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA, CSA, STScI, image processing J. DePasquale", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27. The wording follows `research/data-terms.md` in the workshop.

