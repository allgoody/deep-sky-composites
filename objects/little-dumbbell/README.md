# Little Dumbbell Nebula (M76) — our colour composite

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `little-dumbbell-hubble-layers.zip` (77 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

One master, built from public Hubble exposures: a mosaic of 5 visits, joined by `tools/mosaic.py` and coloured by `../../tools/combine_little_dumbbell.py` (workflow: `../../README.md`). It is the first mosaic of several pointings in this project; how that was done is in [MOSAICS.md](MOSAICS.md). Narrow and wide filters are mixed by approach c of [../ngc-2899/MIXED-FILTERS.md](../ngc-2899/MIXED-FILTERS.md). Each filter has one display colour, in wavelength order; all colour comes from adding the exposures. Processing: Mind Margins, 2026-11-27. The look was reworked the same day after the user's review ("too fuzzy, no depth"): this is the fourth version, chosen by the user.

Approved by the user on 2026-11-27 (the fourth version) and published to the public repository the same day.

## `hubble-5-filters-mosaic.png`

- **Size:** 7578×4782 px, 0.03962"/px (5.00' × 3.16'). **North is 19.1° right of vertical,** east to the left: the frame of the published image, which follows the detector. 30 MB.
- **Data:** Hubble Space Telescope, WFC3/UVIS, programme 17398 "Narrowband Imaging of M76" (PI Christopher Britt), observed 21 to 23 January 2024 in 5 visits (07, 08, 09, 10, 12), 2 exposures per filter per visit. Drizzled visit files from MAST, `hst_17398_<visit>_wfc3_uvis_<filter>_if6q<visit>_drc.fits`: 25 files of 362 MB, 9.06 GB in all. Read from MAST on 2026-11-27.
- **Layout:** two groups of pointings 150" apart (west: 07, 08, 09; east: 10, 12), overlapping in a strip 10" to 34" wide that runs through the centre of the nebula. In the master 3 visits cover most of the right half, 2 most of the left half, and 1 a strip along the top and bottom edges.
- **Filters and colours:**

| Filter | Exposure per visit | In a typical pixel | Light | Used for | Display colour |
|---|---|---|---|---|---|
| F475W | 110 s | 220 s | wide blue-green band (g) | stars only | blue |
| F502N | 1160 s | 2,313 s | oxygen, [O III] 500.7 nm | the gas | azure |
| F656N | 1940 s | 3,861 s | hydrogen, H-alpha 656.3 nm | the gas | orange |
| F658N | 980 s | 1,954 s | nitrogen, [N II] 658.3 nm | the gas | orange-red |
| F814W | 100 s | 200 s | wide far-red band (I) | stars only | red |

  The gas is the sum of the three narrow filters. The stars are a separate layer: their light in the two wide filters, in physical units (`PHOTFLAM`), scaled so that a 5,800 K blackbody is white. F814W is shown red, F475W blue, and the green of a star is the mean of the two, because there is no third wide filter.

- **Made with** (from the `composites-lab` root; about 4 minutes per filter for the mosaic, 7 minutes for the first colour run, 5 with `--reuse`):

```
python -I objects/little-dumbbell/tools/fetch.py objects/little-dumbbell/hubble/src-images
python -I objects/little-dumbbell/tools/mosaic.py objects/little-dumbbell/hubble/src-images objects/little-dumbbell/hubble/out
python -I tools/combine_little_dumbbell.py objects/little-dumbbell/hubble/src-images objects/little-dumbbell/hubble/out
python -I tools/combine_little_dumbbell.py objects/little-dumbbell/hubble/src-images objects/little-dumbbell/hubble/out --reuse --layers
```

  The master is `hubble/out/m76-hubble.png`. Run one heavy step at a time, and do not start the colour run while the mosaic step is still writing.

- **Layers** (`hubble/out/layers/`, not in git): `m76-hubble-<filter>.png` for F502N, F656N, F658N (16-bit grey, on the master's pixels), their `-blur` files, the star layer as `m76-hubble-stars-r/g/b.png`, and `m76-hubble-layers.json` with colours, levels and finishing steps. Same format as NGC 2899.
- **Published image of the same data, for comparison:** ESA/Hubble `heic2408a` (7505×4736 px, 5.01' × 3.16', north 19.1° right of vertical; credit NASA, ESA, STScI, A. Pagan (STScI); its page lists the same five bands and says that red is nitrogen and blue is oxygen). Every run writes ours on its pixels, `hubble/out/m76-hubble-pubframe.png`. Sheets are in [comparison/](comparison/): `python -I objects/little-dumbbell/tools/compare.py objects/little-dumbbell/hubble/out objects/little-dumbbell/hubble/src-images/heic2408a-published.jpg objects/little-dumbbell/comparison`.
- **The look** (settings at the top of the script):
  - Hydrogen is stretched softly and kept low (it traces all the gas and fills the lobes); nitrogen is stretched hard, so it shows only where it is bright and its knots and rims stand out against the blue oxygen. A soft nitrogen stretch was the cause of the first version's fuzziness: it became an even orange fill and washed the bar to white.
  - Local contrast on brightness at three scales: 160 px (the lobes and their cavities, strength 1.0), 40 px (the clouds, 0.9) and 7 px (knots and filaments, 0.8, only where the picture is bright). Saturation 2.0, middle tones slightly darkened.
  - `M76_REGION="x0,x1,y0,y1"` with `--reuse` runs a part of the frame in 35 seconds, for tuning; `tools/region_compare.py` puts it beside the published image.
- **How it compares:** the structure matches feature for feature and pixel for pixel: the bar with its knots, both lobes, the red rims at the two ends of the bar, the double outer shells. Ours has a black sky where the published one is dark brown, more contrast and darker cavities in the lobes, a blue-and-orange bar where it is pink-white, and orange-red rims where it shows yellow-green (it gives hydrogen a colour of its own). The published image is smoother (less grain), holds the faintest outer shells brighter and with finer detail, and has larger, warmer stars.
- **Earlier versions:** `before/master-v1.png` (the first, soft one), `-v2`, `-v3`; sheets in `review/`, `review-v3/`, `review-v4/`. Not for use.
- **Credit line:** `Data: NASA/ESA Hubble Space Telescope, programme 17398 (PI Christopher Britt), from MAST/STScI. Processing: Mind Margins.`
  Long form: "Based on observations made with the NASA/ESA Hubble Space Telescope, obtained from the Mikulski Archive for Space Telescopes at the Space Telescope Science Institute, which is operated by the Association of Universities for Research in Astronomy, Inc., under NASA contract NAS5–26555. These observations are associated with program 17398. Colour composite and processing: Mind Margins."

## Joins

No seam, step or frame edge shows in the master, in the 4K frames, or with the brightness raised 6 times. The join between the two groups crosses the bright bar and cannot be found there (`comparison/crops-bar-centre.jpg`). What made that possible is in [MOSAICS.md](MOSAICS.md): the zero level is matched per detector quarter and exposure, on faint sky only, and the weights are feathered.

## Known defects

- **Grain** in the bar and lobes at full size and in a 1.5× frame: the strong contrast brings it out. The published image is smoother.
- **The brightest part of the bar,** near its south end, is close to white and holds little detail (1.6% of the frame is at or near full white).
- **The lobes are patchier and darker than in the published image:** the cavities are close to black.
- **The faintest outer shells are dim, soft and blotchy** at full size. They lie at 1 to 2 times the noise.
- **The sky near the top and bottom edges** is covered by one visit, where cosmic-ray hits could not be compared between visits. They were removed by other tests; in the crops I checked none is left, but I did not inspect every part of those strips at full size. The faintest stars there (seen only in the narrow filters) are removed with them.
- **Four short strips at the top and bottom edges** (a single visit's chip gap, each about 90 px wide and up to 800 px long, 0.9% of the frame) hold no data of their own: everything but stars there is the median of the surroundings. They lie on empty sky.
- **Field stars are small,** and the brightest star (right of the nebula) has broken diffraction spikes and a slightly blue glow; the published image shows it warm.

## Camera moves

Positions in master pixels (x from the left, y from the top). Frames checked: `python -I objects/little-dumbbell/tools/frames.py objects/little-dumbbell/hubble/out/m76-hubble.png objects/little-dumbbell/hubble/out/frames`.

| Feature | Centre | Note |
|---|---|---|
| whole frame | 3789, 2391 | field 4,262 px high (0.51 frame px per master px): the full width fits 16:9 almost exactly |
| both lobes filling the frame | 3760, 2420 | field 2,880 px high (0.75) |
| the bright bar, with the central pair of stars | 3800, 2380 | 1.0 to 1.5; the join between the pointings runs through it |
| red rim at the south end of the bar | 4300, 3250 | the strongest colour contrast; 1.5 |
| red rim at the north end of the bar | 3050, 1250 | 1.5 |
| left (east) lobe and its outer shells, with the nitrogen wisps at the far left | 2200, 2500 | 1.0; the shells are soft beyond that |
| right (west) lobe and its outer shells | 5500, 2100 | 1.0 |
| brightest star, on dark sky | 6560, 3340 | not as a close-up: the spikes are broken |

**Largest on screen:** 1.5 frame pixels per master pixel on the bar and the red rims, where the grain already shows; 2.0 only briefly at the end of a push-in. The outer shells: 1.0.

## Acceptance check

- [x] every filter has one colour, in wavelength order
- [x] the sky is black, with no coloured specks in the crops checked and no frame edge showing
- [x] stars are white or naturally coloured (the brightest has a slightly blue glow)
- [x] no gap, seam, step or band shows in the 4K frames at the planned push-ins
- [x] the structure matches the published image feature by feature
- [x] full-resolution crops looked at: the bar and its join, both red rims, both lobes, both outer shells, the joins at the top and bottom, a bright star, dark sky
- [x] the master, the layers, the README and the scripts exist
