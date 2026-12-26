# IRAS 22491-1808 — DS-176

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [iras-22491-1808-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.41.0/iras-22491-1808-hubble-layers.zip) (14 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The interacting system occupies the centre of a much larger star field. The curved blue extension runs downwards in the displayed frame. A closer view reveals dust lanes and compact blue knots.

Hubble ACS/WFC, programme 10592 visit 80, 4 May 2006. F435W (1,260 seconds) supplies blue and F814W (720 seconds) supplies red. Both contribute to the synthetic green channel. The [ESA/Hubble comparison potw1323a](https://esahubble.org/images/potw1323a/) is credited to ESA/Hubble & NASA. Both channels come from the calibrated science products.

## Registration and processing

The RGB16 master spans 2,503 × 2,504 pixels at 0.05 arcseconds per pixel. North points approximately 117° left of vertical. Position matching of field sources refined the nominal coordinates by about 75 pixels and the roll by 0.083°. The recipe resamples each science array by its FITS WCS and exposure weights. It subtracts sky, scales the two filters and smooths weaker signals. The colour uses an asinh intensity stretch, a smoothed difference between filters and compression near highlights. The registered grayscale layers have their own display stretches.

Both bands cover the full frame. Reduced exposure near the detector gap leaves a strip of isolated cosmic-ray hits below the galaxy. A local median and the other band help identify unsupported spikes. The recipe replaces them using valid neighbours in the same band. Black in each mask indicates replaced samples, white indicates retained support. F435W has 4,020 replacements (0.064%) and F814W has 25,092 (0.400%). Faint residuals and saturated stars remain. Use calibrated inputs for quantitative work.

Restore the two products in `hubble/src-images/` using `provenance.json` and `inputs-sha256.json`. Supply the official comparison JPEG as `official.jpg` there and run `python -I tools/combine_week2_165_176.py 176 --stage --render --export` from the workshop root. The recipe uses the JPEG only for the paired views.
