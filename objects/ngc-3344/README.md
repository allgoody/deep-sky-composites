# NGC 3344 – seven Hubble filters

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-3344-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.49.0/ngc-3344-hubble-layers.zip) (167 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This 3800 × 3625 RGB16 field uses Hubble WFC3/UVIS imagery at 0.03962 arcsec per pixel. The orientation follows [ESA/Hubble heic1803a](https://esahubble.org/images/heic1803a/). Reference credit ESA/Hubble, NASA. The published image was used for framing and comparison only.

We used seven calibrated MAST DRCs. Programme 13364 visit 22 on 2 March 2014 provided F275W, F336W, F438W, F555W and F814W. Programme 13773 visit 07 on 1 March 2015 added F547M and F657N. WCS reprojection and a small similarity correction for each filter register stars across the two dates. The crop excludes 60 pixels at left, 45 at right, 80 at top and 45 at bottom of the reference-sized projection. White masks mark 73 F547M, one F555W and four F657N samples below one percent nominal weight. Neighbouring measurements within each band supply their weighted estimates.

The UV and blue filters provide cool light. F547M and F555W supply the green and yellow continuum. The longer wavelength pair supplies warm reds. Positive F657N excess relative to F555W increases red contrast in emission knots. This is a display treatment, not a calibrated line map. The registered layers have signal-dependent smoothing and nonlinear stretches. The composite uses local contrast, softer colour noise in faint regions and a highlight shoulder to protect the bright nucleus. Some residual foreground star saturation and fine detector noise remain.

Restore the seven original FITS files and comparison JPEG in `hubble/src-images/`, checking `provenance.json` and `inputs-sha256.json`. From the workshop run `python -I tools/combine_ngc3344_laptop.py --reproject --export`. The master, seven 16-bit display layers, masks and previews are under `hubble/out/`.
