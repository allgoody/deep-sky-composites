# NGC 4689

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4689-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.46.0/ngc-4689-hubble-layers.zip) (125 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes an arm detail and separate records for the 2023 narrowband exposure.

Reddish knots trace the spiral arms around a bright nucleus. The [ESA/Hubble comparison](https://esahubble.org/images/potw2421a/) is credited to ESA/Hubble & NASA, D. Thilker, J. Lee and the PHANGS-HST Team. It was used for visual review only.

## Observations

The six Hubble WFC3/UVIS science mosaics come from MAST. Programme 15654 visit 36 observed F275W, F336W, F438W, F555W and F814W on 28 January 2020. Programme 17502 visit 78 observed F657N on 27 December 2023. The latter records hydrogen alpha, neighbouring nitrogen lines and continuum. Variable sources can change between the two visits. The separate supplement ledger records that last exposure.

## Rendering

All six filters cover the trimmed 3,504 × 3,804 field at 0.03961 arcsecond per pixel. North points 62.1° right of vertical. Centroids of compact sources refine the initial world-coordinate registration. The 343 narrowband matches to F555W have a median residual of 0.32 pixel. Exposure depth varies near the detector join just right of centre.

Ultraviolet light and F438W supply the blue channel. F555W supplies most of the green and F814W supplies most of the red. An approximate narrowband excess over the optical continuum adds red to emission regions. A soft brightness stretch, local contrast and a warmer balance at high continuum brightness distinguish the dusty arms from the nucleus. Smoothing is strongest in faint areas. The 1,000 × 765 detail shows a section of the upper-left arms at the same sampling.

The six grayscale layers retain the original registered signals with a display stretch. White in the masks marks samples where a local same-band median was used before RGB rendering. The filter targets isolated bright outliers lacking nearby corroboration in other filters, and strong negative outliers in low-weight areas. A few residual specks remain, particularly near the detector join. Use the science arrays for measurements.
