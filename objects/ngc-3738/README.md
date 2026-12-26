# NGC 3738 – Hubble ACS starburst portrait

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3738-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.55.0/ngc-3738-hubble-layers.zip) (110 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

[ESA/Hubble potw1243a](https://esahubble.org/images/potw1243a/) credits ESA/Hubble & NASA. The 3995 × 3774 image follows the reference framing at approximately 0.05 arcsec per pixel. The published frame supplies alignment and visual comparison only.

## Exposures and coverage

Programme 12546, visit 29, observed the galaxy on 4 March 2012 in F606W and F814W, 900 s each. Programme 9892, visit 24, supplied a 1,000 s F658N exposure on 8 February 2004. The combination spans eight years. Variable or moving objects can differ in the red line image.

The pipeline transforms flux and exposure weights separately and fits a similarity correction from cross-correlations with the reference. Median patch residuals were 0.06, 0.05 and 0.29 pixels respectively. F658N covers about 84% of the field. Its contribution fades over 28 pixels near unsupported edges and the diagonal gap. Both broadband layers remain visible through those areas. Emission colour can weaken across the gap.

## Display processing

A brightness-dependent blend of fine and smoothed signal precedes a nonlinear stretch. F606W supplies blue light, F814W supplies red, and both contribute to green. The F658N excess after broadband subtraction accents the pink-red knots. The display is unsuitable for quantitative line measurements.

The masks identify weak or missing samples (78 in F606W, 74 in F814W), the narrowband taper and the lower-left spike. A long-axis estimate of the spike's excess relative to neighbouring sky reduces it separately in each broadband image. Isolated high values in low-weight areas were screened by checking the other band for a counterpart. These flagged neighbourhoods cover 30,539 and 29,781 pixels respectively. The display estimates those samples and the tiny broadband gaps from same-filter neighbours. Some compact objects may be affected. A separate control retains the original spike and outliers and omits the weak samples.

## Reproduction

Run `python -I tools/combine_ngc3738_laptop.py --reproject --control` then `python -I tools/combine_ngc3738_laptop.py --export` from the workshop root with the archived FITS files and original reference JPEG under `objects/ngc-3738/hubble/src-images/`. The master and three display layers are 16-bit. The control is `measured-only.png`.

