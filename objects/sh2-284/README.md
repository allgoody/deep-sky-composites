# Sh2-284 — the bipolar jet of S284p1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [sh2-284-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.42.0/sh2-284-webb-layers.zip) (110 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes measured-only.png with missing samples shown in black (0.029% of the field).

This view isolates the outflow of the massive protostar [S284p1](https://doi.org/10.3847/1538-4357/addf4b) within the larger Sh2-284 region in Monoceros. The two red lobes run from the upper left to the lower right. The long straight rays from bright stars are telescope diffraction.

JWST NIRCam programme 2317, observation 001, 19 October 2022. The [ESA/Webb comparison weic2519a](https://esawebb.org/images/weic2519a/) is credited to NASA, ESA, CSA, STScI, Y. Cheng (NAOJ) and J. DePasquale (STScI). The display combines six independent calibrated images. F162M and F182M contribute blue, F200W and F356W primarily green, F405N and the molecular hydrogen band F470N primarily red. These are all infrared observations.

## Framing and colour

The private recipe `tools/combine_sh2284_laptop.py --export` uses each SCI image and WHT map to resample onto a common plane at 0.03123 arcseconds per pixel. The long-wave data have coarser native sampling. North points 10.3° right of vertical. A trim of 102 pixels from the right avoids an outer gap in the short-wave mosaics, leaving both jet tips within 2896 × 2866 pixels.

A narrow column correction, adaptive smoothing and independent asinh stretches bring out faint emission. The colour rendering increases local contrast on fine scales and compresses bright highlights. Saturation, residual banding and variations in coverage remain. The six grayscale layers retain black wherever support is absent, with white on the masks indicating supported samples.

## Interpreting the alternate view

A total of 2,404 pixels (0.029% of the field) lack support in at least one band, chiefly near bright stars. At those locations the colour image estimates the missing channel from neighbouring samples in that filter. This does not recover the true appearance or brightness of a saturated star. The alternate `measured-only.png` marks these locations in black. All remaining image pixels match exactly. Use the original science products for measurements.

The ledgers identify each MAST product, observation, delivered byte length and SHA-256. All six products carry pipeline version 3.0.0 and processing dates of 18 October 2026. Their lengths differ from older CAOM archive records. The earlier checksums cannot verify this revision. Retain the delivered versions for reproducibility.
