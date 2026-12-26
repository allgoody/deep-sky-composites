# NGC 6984

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6984-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.36.0/ngc-6984-hubble-layers.zip) (50 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Observations

This portrait uses Hubble WFC3/UVIS programme 13782, visit 01, observed on 2 June 2015. The six MAST drizzle products are identified in `inputs-sha256.json`. The selection includes F275W and F665N from the same visit as F336W, F438W, F555W and F814W. All six filters are listed for the [2021 ESA/Hubble release](https://esahubble.org/images/potw2144a/).

The 2021 release combines new observations with [2013 imaging](https://esahubble.org/images/potw1344a/). The older view shows SN 2013ek close to the location of SN 2012im. This rendering uses the later epoch throughout, including the supernova site. Transient brightness and stellar colours can differ from either published image.

## Display

The 2,010 × 2,470 field retains both spiral arms and ends before the common vertical WFC3 detector gap, excluding two bright field stars to the right of the galaxy. All six filters have positive weights throughout the cropped field. The display scale is 0.0396 arcsec per pixel. The framing follows the 2021 release. Its JPEG serves only for comparison and framing.

The optical colours derive from F438W, F555W and F814W. F275W and F336W accent hot stars and young associations. Red emission represents F665N excess after subtracting an approximate continuum. This processing highlights the structure of the arms without isolating individual emission lines. The grayscale layers have their own asinh stretch. Nonlinear local contrast, smoothing and isolated outlier rejection affect the display. Stellar peaks can saturate and residual grain or detector streaks may remain. Use calibrated FITS for quantitative work.

Private workflow runs `tools/combine_134135_laptop.py 135 --project --export`.

## Reference

[Cosmic Fireworks, ESA/Hubble potw2144a](https://esahubble.org/images/potw2144a/) by ESA/Hubble & NASA, D. Milisavljevic.
