# NGC 3597 | DS-152

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3597-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.47.0/ngc-3597-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes the measured-only alternate with one unsupported sample masked.

This four-colour view covers the inner 548 × 424 pixels (approximately 25 × 19 arcseconds) at the Hubble WFPC2 Planetary Camera scale of 0.04553 arcsecond per pixel. The field is smaller than the published picture to exclude the detector edges at different telescope orientations. The paired review trims the reference to the same sky using matched features.

## HST data and registration

- Programme 5212, 19 February 1994. F555W, 1100 s, from the combined archive product.
- Programme 6861, 16 May 1997. F450W, 5200 s, and F702W, 5000 s. The colour folder contains four calibrated PC exposures per filter. The drizzled versions of these same data provide field alignment, background and outlier checks. Their integration time is counted once.
- Programme 8214, 22 March 2000. F606W, eight 1100 s calibrated exposures, PC detector 1, in the native folder. The lower-resolution single-exposure drizzle u5cv0301r_drz.fits served as a diagnostic only. It supplies no image data.

The 19 files in the main, native and colour source ledgers record these products and their SHA-256 values. WCS registration includes a 47 × 31 pixel translation and slight rotation for the earlier F555W visit. A robust fit to compact features corrects residual distortion in the calibrated PC images before median combination. The median matched residuals for F450W, F606W and F702W are 0.19, 0.28 and 0.16 pixel. The different epochs, sampling and telescope offsets can still affect individual source colours.

## Display and masks

F450W supplies most of the blue. F555W dominates green. F702W dominates red. F606W contributes to all three channels and carries fine brightness detail. The processing uses an asinh stretch, stronger contrast for compact structures, a soft highlight shoulder and slight colour averaging in faint regions. No detail from the reference enters the image. Faint stars and dust look softer than in the comparison. The layers are stretched for viewing.

F450W and F702W favour the native exposures in bright regions and the drizzle in faint regions. White in the fallback masks identifies outlying native samples and their immediate neighbourhoods where the same-band drizzle takes over. White in the weak masks marks low-weight samples treated with a local weighted average in the same band. Only F555W has weak samples (887), including one completely unsupported pixel. The unsupported mask marks that pixel, black in the grayscale layer. The alternate measured-only.png blacks out just this one pixel of the primary and leaves the rest unchanged.

To rebuild, restore the source files and official.jpg under hubble/src-images. Run hubble/out/combine_ngc3597.py with the workshop Python -I and the arguments --prep --force --native --export. These are display products and unsuitable for photometry.

[Published comparison, potw1602a](https://esahubble.org/images/potw1602a/). Credit ESA/Hubble & NASA. Acknowledgement Judy Schmidt.
