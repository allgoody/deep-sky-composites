# NGC 2500 – five Hubble filters

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2500-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.49.0/ngc-2500-hubble-layers.zip) (126 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a JPEG without background correction.

This 3832 × 3749 RGB16 composite uses Hubble WFC3/UVIS measurements from programme 13364, visit 38, on 28–29 August 2013. The five calibrated MAST DRCs span F275W, F336W, F438W, F555W and F814W. The shorter wavelengths supply blue and violet, the visible bands blue through green, and the longest band warm red. Weighted smoothing, nonlinear stretches and local contrast bring out the faint arms and bright star clusters. Five grayscale 16-bit display layers accompany the master.

The field follows the orientation of [ESA/Hubble potw1728a](https://esahubble.org/images/potw1728a/), credit ESA/Hubble & NASA. The reference provided a framing and star alignment check. WCS reprojection with small similarity corrections preserves the scale of 0.03962 arcsec per pixel. The crop excludes 204 pixels at left, 160 at right, 35 at top and 90 at bottom, avoiding unsupported edges and a partially clipped foreground star. White weak masks identify two samples in F275W and one in F555W below one percent nominal weight. Each was estimated from nearby readings in that same band.

## Background correction

The right side carries a broad vertical excess in F814W and a weaker one in F555W. Each filter uses its own smoothed low-percentile sky measurements in 30 × 320 pixel cells across columns 2800–3819 of the projected field. Positive excess above the interpolated edge baseline was subtracted. In F814W an additional column profile after a small shear reduces narrower streaks. The background masks show where corrections exceed 0.0003 electrons per second. These estimates can attenuate diffuse light. Fine instrumental traces and faint diffraction lines remain. The uncorrected JPEG is included for comparison. The composite is for display, not quantitative measurements.

Restore all five FITS inputs and the reference JPEG to `hubble/src-images/`, checking `provenance.json` and `inputs-sha256.json`. From the workshop run `python -I tools/combine_ngc2500_laptop.py --reproject --export`. Outputs are in `hubble/out/`.
