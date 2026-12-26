# NGC 4605 – five Hubble filters

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4605-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.50.0/ngc-4605-hubble-layers.zip) (111 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This 4117 × 3286 RGB16 field uses Hubble WFC3/UVIS at the native 0.03962 arcsec per pixel. Programme 13364 visit 23 observed this galaxy on 22 August 2013. The five calibrated MAST DRCs span F275W, F336W, F438W, F555W and F814W. The shorter wavelengths provide blue and violet, the visible bands blue and green, and the longest band warm red.

The orientation follows [ESA/Hubble potw1418a](https://esahubble.org/images/potw1418a/). Credit ESA/Hubble & NASA. Acknowledgement D. Calzetti (University of Massachusetts) and the LEGUS Team. The reference provided a framing and alignment check only. WCS reprojection and a fitted similarity transformation align stars across the field. The master excludes a ten-pixel border. White weak masks identify four F275W samples, four F336W and three F438W below one percent nominal weight. They were estimated from adjacent readings within the same filter.

Five registered 16-bit display layers use signal-dependent smoothing and nonlinear stretches. Local contrast and highlight compression protect the dust lanes and bright stellar groups. The image is for display, not quantitative photometry.

Restore the five FITS inputs and published JPEG to `hubble/src-images/`, checking `provenance.json` and `inputs-sha256.json`. Run `python -I tools/combine_ngc4605_laptop.py --reproject --export` from the workshop. The master, layers, masks and comparisons are in `hubble/out/`.
