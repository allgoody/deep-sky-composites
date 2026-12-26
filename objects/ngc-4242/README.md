# NGC 4242

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4242-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.35.0/ngc-4242-hubble-layers.zip) (135 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Observations

This six-band view uses Hubble WFC3/UVIS programme 13364 visit 41 (F275W, F336W, F438W, F555W, F814W) and programme 13773 visit 17 (F657N, 1,545 s). The narrowband image, observed on 13 April 2015, supplements the original 2014 visit. It captures the bright emission regions that stand out in the published Hubble view. See `inputs-sha256.json` for the six MAST product filenames and SHA-256 digests.

## Display

The 3,968 × 3,512 RGB16 field uses 0.03962 arcsec pixels. Header astrometry and small corrections from matched stars align the visits to the F438W grid. A modest trim excludes the low-weight edges. The observatory JPEG provides visual comparison and framing only.

The main colour contrast comes from F438W, F555W and F814W. The shorter UV wavelengths accentuate hot stars and knots. Smoothed F657N excess above an approximate broadband continuum supplies red and pink. The nonlinear display is unsuitable for quantitative emission-line measurements. The six grayscale layers have their own asinh stretch. All six projected weight maps are positive across the full crop. The renderer suppresses isolated outliers and smooths faint sky more than compact sources. The RGB mix also limits isolated F657N peaks where exposure weights fall in the detector overlap. Variable stars, detector boundaries and residual grain can affect colour. Use the FITS products for photometry.

Private workflow runs `tools/combine_128129_laptop.py 128 --project --export`.

## Reference

[Dim and diffuse, ESA/Hubble potw1729a](https://esahubble.org/images/potw1729a/) by ESA/Hubble & NASA.
