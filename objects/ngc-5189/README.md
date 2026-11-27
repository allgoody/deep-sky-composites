# Spiral Planetary Nebula (NGC 5189): our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `ngc-5189-hubble-layers.zip` (65 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

This is one approved master, built from public Hubble exposures with `../../tools/combine_ngc5189.py` (workflow: `../../README.md`).

- Each filter has one display colour, in wavelength order. All colour comes from adding the exposures.
- The gas comes from the three narrow filters. The stars are a separate layer, built from the two wide filters (the mixed-filter method of [NGC 2899](../ngc-2899/MIXED-FILTERS.md), approach c).
- Processing: Mind Margins, 2026-11-27. The user approved the look on 2026-11-27.

To use it in an episode, copy the PNG into the episode's `src-images/`, and the layers too if the image is built on screen. Put the details below into the research sheet and `description.md`.

## `hubble-5-filters.png`

- **Size:** 3964×3979 px, 0.03962"/px (2.62′ × 2.63′), 18 MB.
- **Orientation:** the same as the published image: north 43.7° left of vertical.
- **Frame:** the published image's frame, less the strips at the top (140 rows) and the bottom (105 rows). Only one exposure of three covers those strips, so cosmic rays cannot be removed there. The published image's top-left corner is at master pixel (0, −140).
- **Data:**
  - Hubble Space Telescope, WFC3/UVIS, programme 12812, PI Zoltan Levay (Hubble Heritage).
  - Visit 04, observed 6 July 2012.
  - Drizzled visit files from MAST, `hst_12812_04_wfc3_uvis_<filter>_ibxl04_drc.fits`, 446 MB each, 2.23 GB in all.
  - Programme, PI, visit and filters were read from MAST on 2026-11-27 (`tools/survey.py`); the date and exposures from the file headers.
- **Filters and colours:**

| Filter | Exposure | Light | Used for | Display colour (RGB) | Level |
|---|---|---|---|---|---|
| F502N | 8400 s, 6 exposures | oxygen, [O III] 500.7 nm | the gas | azure (0.00, 0.64, 1.00) | 1.00 |
| F606W | 300 s, 3 exposures | wide V band | stars only | blue channel of the star layer | — |
| F657N | 3900 s, 3 exposures | hydrogen, H-alpha 656.3 nm (the band also takes in the [N II] lines beside it) | the gas | orange (1.00, 0.60, 0.20) | 0.55 |
| F673N | 4200 s, 3 exposures | sulphur, [S II] 671.6 and 673.1 nm | the gas | red-orange (1.00, 0.30, 0.03) | 0.42 |
| F814W | 360 s, 3 exposures | wide I band | stars only | red channel of the star layer | — |

  - **The star layer:** the stars' light in F606W (blue) and F814W (red), in physical units (`PHOTFLAM`). It is scaled so that a 5,800 K blackbody comes out white. Green is the mean of the two.
  - With only two wide filters, star colours run from blue-white to orange, with less range than with three filters.

- **Made with** (from `composites-lab`; a full run takes about 6 minutes, `--reuse` about 2):

```
python -I objects/ngc-5189/tools/fetch.py objects/ngc-5189/hubble/src-images
python -I tools/combine_ngc5189.py objects/ngc-5189/hubble/src-images objects/ngc-5189/hubble/out --layers
python -I tools/combine_ngc5189.py objects/ngc-5189/hubble/src-images objects/ngc-5189/hubble/out --reuse --layers
```

  The master is `hubble/out/ngc5189-hubble.png`, copied here.

- **Published image of the same data, for comparison:**
  - ESA/Hubble `heic1220a`, 3964×4224 px, field 2.62′ × 2.79′, north 43.7° left of vertical, centre 13h 33m 32.79s, −65° 58′ 26.39″.
  - Its page lists the same five filters.
  - Every run writes side-by-sides, 1:1 crops and 1.5× push-ins to `hubble/out/`. The review sheets are in `hubble/out/review/`.
- **How it compares:**
  - The structure matches feature for feature: the bright bar through the centre, the bubbles of the interior, the orange rims and lobes, the radial rays at the bottom and the fragments at the upper left.
  - Ours has a black sky where the published one is dark brown.
  - Our orange is redder where the published one is yellow-orange.
  - Our stars are a little more numerous and whiter.
  - The bright star at the bottom has an orange glow in ours, a yellow one with rings in the published image.

### How it was made

What is new compared with NGC 2899:

- **Frame:**
  - The drizzled files are north-up, and the field is turned about 45° in them.
  - Every filter is reprojected once (bicubic) straight onto the published frame, as for the Butterfly. This keeps the whole field and allows a pixel-for-pixel comparison.
- **The chip gap:**
  - It crosses the nebula horizontally, through the bright bar, at master rows of about 1880 to 2060.
  - In every filter, 2 of the 3 dithers cover it (6 for F502N), so it holds no empty pixel and no sky had to be filled in.
  - A few thin slivers inside the band, 1 to 4% of it, are seen by one exposure only. The low-coverage rule covers them: there, everything sharp counts as a hit and a star needs 3 filters.
  - No step, band or change in grain shows at 1.5×.
- **Gas knots taken for stars:**
  - F606W and F814W both contain emission lines of the gas, so compact knots shine in both wide filters, looked like stars and were flattened into cyan patches.
  - Fix (`GAS_RATIO`): a place that puts more than 6 times as much light into the narrow filters as a star of the same wide-filter brightness is gas, and stays in the narrow filters.
- **Bleed trails:**
  - The two brightest stars saturate in every filter, narrow ones included. Their charge runs along the detector columns, which are vertical in this frame.
  - After drizzling, the trail stays under the saturation level.
  - The trail is found as a ridge far brighter than its own row, at least 21 px tall, that runs into a saturated star core. It is replaced in every filter by the star's own round profile: the median at each distance from the star, measured beside the trail.
  - Simpler fills failed: filling from the sides left box-shaped cores, and a plain vertical-streak test also caught the pixels just above and below any bright star.
- **White points of the gas** are measured after the stars are taken out. With the stars in, the 99.9th percentile of F673N was set by stars and came out 7 times too high.
- **Bright stars' glow:**
  - WFC3 scatters far-red light inside the detector, so F814W puts a wide red halo around the brightest stars.
  - Their glow gets only 15% of the measured tint (`BIG_TINT_CUT`).
- **Palette:**
  - [O III] gets a hard stretch (softening 0.07), so it is blue in the interior.
  - H-alpha and [S II] get soft stretches (0.02 and 0.03), so the outer rims and lobes are orange.
  - Saturation 1.5.

## Layers for the video: `hubble/out/layers/` (not committed, 63 MB)

- **Gas:** the three narrow filters as 16-bit grey PNGs on the master's pixel grid, each with its blurred copy.
- **Stars:** the star layer as three 16-bit grey PNGs (red, green, blue).
- **Recipe:** `ngc5189-hubble-layers.json` gives the colours, levels and finishing steps, in the same format as NGC 2899.
- **Check:** layer × colour × level, then local contrast, saturation, the stars and the soft shoulder, rebuild the master to within 0.08% on average.
- **To show one gas alone,** show its layer in its colour.
- **To regenerate them,** run the command above with `--layers`.

## Features worth a camera move

Pixel positions in the master, (x, y) from the top left.

| Feature | Position | Note |
|---|---|---|
| Whole nebula | (1982, 1990) | Portrait: fills the frame height at 0.54 frame px per master px. |
| The bright bar through the centre: white and blue gas with orange knots | (1982, 1845) | The best 1.5× push-in; it crosses the chip gap cleanly. |
| Left end of the bar: orange streamers beside the blue gas | (1189, 2183) | |
| Upper-right rim: dark knotted filaments in front of orange gas | (3092, 1043) | |
| Lower-left lobe: a soft orange fan of streaks | (396, 3450) | Hold or drift; little fine detail. |
| Long orange rays below the nebula | (2616, 3239) | |
| Orange fragments at the upper left | (793, 980) | |
| Comet-shaped knot in the sky left of the nebula | (826, 1625) | Small; best seen in a push-in to the left of the bar. |
| Brightest field star, with spikes | (1645, 3830) | Do not end a push-in on it (see defects). |

**Largest size on screen:** hold the whole object at up to 1.0 frame px per master px, and push in to 1.5. 2.0 is soft and grainy: use it only briefly, at the end of a move.

## Known defects

- **Grain** in the faint outer gas, about as in the published image. It shows from about 1.5 frame pixels per master pixel.
- **A small red speck,** about 5 px, at about (455, 2065), just below the chip gap on the left. It is a leftover cosmic-ray hit and is visible only in a push-in right there.
- **Bright star at (1645, 3830):** its halo has some radial texture and an orange tint. Part of it is F814W light scattered in the detector. The published image shows it yellow with rings.
- **Faint stars:** a few of the faintest are missing in the chip-gap band, where a star needs 3 filters.
- **Interpolation:** the image was resampled once (bicubic) to turn it into the published orientation.

No gap, seam, step or frame edge shows in the 4K frames at 1.5×.

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 12812 (PI Z. Levay), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA and the Hubble Heritage Team (STScI/AURA)", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-27. The wording follows `research/data-terms.md` in the workshop.

## Other files

- `tools/survey.py` lists programme 12812 in MAST (TAP service).
- `tools/fetch.py` downloads the five files and the published JPG; `--sizes` lists them first.
- `hubble/src-images/` (2.23 GB) and `hubble/out/` are ignored by git.
