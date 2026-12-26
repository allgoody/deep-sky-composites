# WR 140 — dust shells

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [wr-140-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.40.0/wr-140-webb-layers.zip) (7 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes MAST product identifiers, SHA-256 checksums and processing notes. The ZIP includes measured-only.png with unsupported samples black and white-limit.png marking clipped cores. The ZIP also includes one mask per filter. See the processing notes for the mask values.

The curved arcs are circumstellar dust. Strong straight diffraction rays cross the arcs, and the centre is saturated. The image retains those rays. A white patch of 357 pixels (0.049%) marks the unsupported stellar core without reconstructing the binary.

## Observations

JWST MIRI imaging, programme 1349, observation 058, 27 July 2022. Three calibrated Level 3 mosaics supply F770W (blue), F1500W (green) and F2100W (red). The [ESA/Webb comparison](https://esawebb.org/images/WR140a/) credits NASA, ESA, CSA, STScI and JPL-Caltech. Credit the underlying data to NASA, ESA, CSA, STScI and the JWST programme 1349 team. Colour and processing by Mind Margins.

## Reconstruction and limits

Use the three files recorded in `provenance.json` and verify against `inputs-sha256.json`. All three came from the live MAST delivery endpoint with calibration version 3.0.0 on the products dated 20 October 2026. Recorded live file lengths supersede earlier CAOM catalogue lengths. The older checksums cannot authenticate this revision. Retain the verified files if a future archive revision differs.

The private recipe `tools/combine_week2_141_151.py 151 --export` uses each SCI image and WHT support. It aligns the three bands to a 1030 × 710 tangent plane at 0.110918 arcseconds per pixel, with north 86.7° left of vertical. The crop is centred on the binary and avoids the uncovered exterior. Each filter uses a smooth local tenth-percentile background, a separate asinh stretch and modest channel mixing. This suppresses very broad emission and changes relative intensities. Use the original FITS files for photometry.

The grayscale layers retain black wherever support is missing. Filter masks are white on supported samples, and `white-limit.png` is white only where the display marks saturation. In `measured-only.png`, those pixels remain black.
