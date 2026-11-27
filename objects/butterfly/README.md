# Butterfly Nebula (NGC 6302): our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `butterfly-hubble-layers.zip` (52 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One approved master, built from public Hubble exposures with `../../tools/combine_butterfly.py` (workflow: `../../README.md`). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-26 and 27. The user approved the look on 2026-11-27.

To use it in an episode, copy the PNG (and the layers, if the image is built on screen) into the episode's `src-images/`, and put the details below into the research sheet and `description.md`.

## `hubble-6-filters.png`

- **Size:** 3672×4052 px, 0.04"/px (147" × 162").
- **Orientation:** the same as the published image: north 128.4° clockwise from straight up.
- **Frame:** the largest rectangle that all six filters cover, less 70 px at the top and bottom. It contains the published frame except 13 px at its top and 45 px at its bottom.
- **Published centre:** RA 258.4323°, Dec −37.1035° sits at master pixel (1924, 2042), counted from the top left.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 11504 (PI K. Noll), observed July 2009 (the Servicing Mission 4 early release observations).
  - Visit-level drizzled files from MAST, `hst_11504_<visit>_wfc3_uvis_<filter>_iaco<visit>_drc.fits`, 2.94 GB.
  - Visit 01 holds F502N, F656N and F658N; visit 02 holds F373N, F469N and F673N, on a different pixel grid.
  - Programme number and PI read from MAST on 2026-11-26.
- **Filters and colours:**

| Filter | Light | Display colour (RGB) | Level |
|---|---|---|---|
| F373N | oxygen, [O II] 372.7 nm | violet-blue (0.20, 0.30, 1.00) | 0.85 |
| F469N | helium, He II 468.6 nm | blue (0.10, 0.45, 1.00) | 0.35 |
| F502N | oxygen, [O III] 500.7 nm | teal (0.00, 0.75, 0.75) | 0.50 |
| F656N | hydrogen, H-alpha 656.3 nm | yellow-orange (1.00, 0.60, 0.20) | 0.15 |
| F658N | nitrogen, [N II] 658.3 nm | orange (1.00, 0.50, 0.05) | 0.62 |
| F673N | sulphur, [S II] near 672 nm | red-orange (1.00, 0.30, 0.05) | 0.38 |
| stars | the stars' light from all six filters | white | 1.0 |

- **Made with:** `python -I tools/combine_butterfly.py objects/butterfly/hubble/src-images objects/butterfly/hubble/out --layers`. About 7 minutes; `--reuse` takes about 2. `python -I tools/fetch_butterfly.py objects/butterfly/hubble/src-images` downloads the data again.
- **Published image of the same data, for comparison:** ESA/Hubble `heic0910h`.
  - Its page lists the same six filters: U 373 nm, He II 469 nm, [O III] 502 nm, H-alpha 656 nm, [N II] 658 nm, [S II] 673 nm.
  - Size 3526×4110 px, field 2.35′ × 2.74′.

### How it was made

What is new compared with the Ring Nebula:

- **One frame for two visits:**
  - The six filters were taken in two visits on different pixel grids. Both drizzled products are north-up, so the footprint is a tilted rectangle inside a half-empty grid.
  - Every filter is reprojected once (bicubic) straight onto the frame of the published image. That rectangle holds the whole common footprint with no empty corners, and ours can be compared with the published image pixel for pixel.
- **No starlight filter:**
  - Stars are found where at least 2 filters are sharp. Their light is taken out of all six filters and becomes one white layer of its own.
  - Star discs are small on the nebula and large on empty sky (to take in the spikes and rings of bright stars), but cut back where they reach the nebula.
  - On very bright nebula only clear stars are treated as stars, because the knots of the inner lobes are sharp in several filters too.
- **Separate stretches separate the gases:** [O II] and [N II] trace nearly the same gas. A hard stretch on [O II] (blue only where the gas is bright) and a soft one on [N II] (orange lifted in the faint outer filaments) give white inner lobes with orange edges. Mixing them with similar stretches gave one lavender hue everywhere.
- **Range compression:**
  - The brightness is divided by a copy blurred over 100 px. This is one factor per pixel, the same for every filter. It lowers the very bright waist and lifts the faint outer wings.
  - Then local contrast at 40 px, and fine contrast at 4 px on the bright areas only, so the thin loop of filament on the inner lobe survives.
  - The stretched filters are not capped at 1.2 before this step, otherwise the inner lobe goes flat.
- **Saturation 1.5, then the soft shoulder,** as in the workflow.

## Layers for the video: `hubble/out/layers/` (not committed)

Each filter as a 16-bit grey PNG on the master's pixel grid: `butterfly-hubble-ours-<filter>.png`, plus `butterfly-hubble-ours-stars.png`.

- The range compression and local contrast are already in the layers.
- `layers.json` gives each layer's colour and level. The sum of layer × colour × level, plus the stars, then saturation 1.5 and the soft shoulder, rebuilds the master: mean difference 0.04%, at most 12% in a few pixels where a layer is capped at 1.
- To show one gas alone, show its layer in its colour.
- To regenerate the layers, run the command above.

## Features worth a camera move

Pixel positions in the master, (x, y) from the top left:

| Feature | Position | Note |
|---|---|---|
| The waist: dark dust lane across the centre, where the hidden central star is | (1994, 1878) | the 1.5× push-in here holds up well |
| Bright loop of filament on the inner edge of the upper lobe | (2096, 1849) | thin, white; best at 1.5× |
| Upper lobe: white-lavender bowl and orange finger-like filaments | (2559, 1302) | |
| Lower wing: white streamers and long orange filaments | (1501, 2659) | |
| Left wing: orange rippled edge | (796, 1919) | |
| Faint greenish-brown cone of light above the waist | (1600, 1220) | soft; a slow pan rather than a push-in |
| Brightest field star, with diffraction spikes | (609, 2594) | |

The whole object fills the frame, which is portrait. For a 16:9 view of the whole butterfly, the video can turn the master so that the wings lie across the frame.

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 11504 (PI K. Noll), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA and the Hubble SM4 ERO Team", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-26. The wording follows `research/data-terms.md` in the workshop.

## Known defects and differences from the published image

- **Deep teal:** the deep teal of the darkest gaps inside the wings is dark brown in ours.
- **Faint stars:** fewer than published. Our sky is kept clean; the published sky shows its noise and with it more faint stars.
- **Star colour:** all stars are white. There is no starlight filter, so their colours cannot be measured.
- **Bright star at (609, 2594):** a small optical ghost of it sits about 35 px to its left. It is in the data.
- **Interpolation:** the image was resampled once (bicubic) to turn it into the published orientation.

## Other files, not committed

- `hubble/src-images/`: the six FITS files (2.94 GB) and `heic0910h-published.jpg`.
- `hubble/out/`: the comparisons (`compare-ours-left-published-right.jpg`, `detail-*.jpg`, `pushin-1.5x-*.jpg`, `review-details-*.jpg`), the layers and the cache.
