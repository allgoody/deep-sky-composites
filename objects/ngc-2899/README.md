# NGC 2899 — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `ngc-2899-hubble-layers.zip` (33 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One master, built from public Hubble exposures with `../../tools/combine_ngc2899.py` (workflow: `../../README.md`). It is the first composite that mixes narrow and wide filters; how that was solved is in [MIXED-FILTERS.md](MIXED-FILTERS.md). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-26 and 27.

To use it in an episode, copy the PNG into the episode's `src-images/` and put the details below into the research sheet and `description.md`.

## `hubble-6-filters.png`

- **Size:** 3780×3780 px, 0.03962"/px (2.50' across), north up, east left. 12 MB.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 17855 "Narrowband Imaging of NGC 2899" (PI Christopher Britt), observed 8 January 2025, one visit, 2 exposures per filter. Drizzled visit files from MAST, `hst_17855_01_wfc3_uvis_<filter>_ifie01_drc.fits`, 256 MB each, 1.54 GB in all. Read from MAST on 2026-11-26.
- **Filters and colours:**

| Filter | Exposure | Light | Used for | Display colour |
|---|---|---|---|---|
| F438W | 120 s | wide blue band (B) | stars only | blue |
| F502N | 1800 s | oxygen, [O III] 500.7 nm | the gas | azure |
| F555W | 120 s | wide green-yellow band (V) | stars only | green |
| F656N | 2700 s | hydrogen, H-alpha 656.3 nm | the gas | orange |
| F658N | 1200 s | nitrogen, [N II] 658.3 nm | the gas | orange-red |
| F814W | 120 s | wide far-red band (I) | stars only | red |

  The gas is the sum of the three narrow filters. The stars are a separate layer: their light in the three wide filters, in physical units (`PHOTFLAM`), scaled so that a 5,800 K blackbody is white. Star light is taken out of the narrow filters where the wide filters show a star.

- **Made with** (from `composites-lab`; the first run takes about 3.5 minutes, `--reuse` about 1 minute):

```
python -I objects/ngc-2899/tools/fetch.py objects/ngc-2899/hubble/src-images
python -I tools/combine_ngc2899.py objects/ngc-2899/hubble/src-images objects/ngc-2899/hubble/out --approach c
python -I tools/combine_ngc2899.py objects/ngc-2899/hubble/src-images objects/ngc-2899/hubble/out --approach c --reuse --layers
```

  The master is `out/ngc2899-hubble-c.png`. The other approaches (`a`, `b`, `d`) are the comparison only.

- **Published image of the same data, for comparison:** ESA/Hubble `heic2505d` (3900×3894 px, 2.58' across, north 4.0° right of vertical; its page lists the same six bands). Every run writes ours turned to that frame, `out/ngc2899-hubble-c-pubframe.png`. Sheets are in [comparison/](comparison/).
- **How it compares:** the structure matches feature for feature (rims, pillars, the dark fingers, the knots in the interior). Stars match in colour: the same blue-white and orange stars, the same red star at the top. Ours has a black sky where the published one is dark grey, an orange outer rim where it is orange with lilac zones, and a steel-blue interior where it is teal. The published image shows the faintest outer haze a little further out.

## Known defects

- **Grain** in the faint outer gas and the interior, about as in the published image. It shows from about 1.5 frame pixels per master pixel.
- **A few small dark or blue specks** left in the gas (single-filter detector defects below the cleaning threshold), 2 to 6 px. Visible in a 1.5× push-in if you look for them.
- **Ragged glow** around the two central stars and a few other bright stars on the nebula: the edge of the star layer follows the noise. Visible at 2×.
- **Faint short streaks** below 2 or 3 bright stars (charge trails along the column). The published image has them too.
- **Stars in the chip-gap bands** (two thin bands across the middle, covered by one exposure only) need 3 filters to count as stars, so a few of the faintest there are missing.
- The faintest outer haze is not as deep as in the published image.

No gap, seam, step or frame edge shows in the 4K frames.

## Camera moves

Positions in master pixels (x from the left, y from the top). Frames checked: `python -I objects/ngc-2899/tools/frames.py objects/ngc-2899/hubble-6-filters.png objects/ngc-2899/hubble/out/frames`.

| Feature | Centre | Note |
|---|---|---|
| whole nebula | 1960, 1900 | field 2,800 px high (0.77 frame px per master px); the nebula is about 3,100×2,300 px |
| south-west rim: bright pillars and fingers pointing at the centre | 2330, 2080 | the strongest push-in |
| north-east rim: dark fingers on the bright edge, comet-shaped knot | 1860, 1640 | |
| blue interior with the central pair of stars and a blue star | 2030, 1960 | |
| bright blue-white star with spikes, on the gas | 1150, 2580 | |
| red and blue star pair in the sky above the nebula | 1960, 290 | |

**Largest size on screen:** hold at up to 1.0; push in to 1.5 frame pixels per master pixel. 2.0 is soft and grainy: only briefly, at the end of a move.

## Layers

`out/layers/` (made with `--layers`, not committed): the three narrow filters as 16-bit grey PNGs with their blurred copies, the star layer as three 16-bit grey PNGs (red, green, blue), and `ngc2899-hubble-c-layers.json` with colours, levels and the finishing steps. Same format as `combine.py --layers`, plus the `stars` entry.

## Credit line

- **Short:** `Data: NASA/ESA Hubble Space Telescope, programme 17855 (PI C. Britt), from MAST/STScI. Processing: Mind Margins.`
- **Long form:** as in `CREDITS.md` of the public repository (`../deep-sky-composites/CREDITS.md` from the workshop), with this programme number.
- The published image's own credit, "NASA, ESA, STScI", applies only to that picture, not to this composite.

Programme number and PI were read from MAST on 2026-11-26. The wording follows `research/data-terms.md` in the workshop.

## Other files

- `tools/survey.py` lists the programme in MAST, `tools/fetch.py` downloads the six files and the published JPG (`--sizes` lists them first), `tools/compare.py` builds the comparison sheets, `tools/frames.py` the 4K stills.
- `hubble/src-images/` (1.54 GB) and `hubble/out/` are ignored by git.
