# NGC 5949

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5949-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.36.0/ngc-5949-hubble-layers.zip) (66 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Observations

This dwarf galaxy in Draco shows a central bar, curved dust lanes and young blue stellar knots. Five Hubble WFC3/UVIS images from programme 13364 visit 31 were taken on 14 October 2013. The filters are F275W, F336W, F438W, F555W and F814W. The filenames and SHA-256 digests in `inputs-sha256.json` identify the MAST drizzle products.

## Display

The 3,952 × 1,980 RGB16 field follows the Hubble release at 0.03962 arcsec per pixel. The small trim removes the low-weight strip near the lower edge and thin corners with poor coverage. All five filters have positive weight across the crop. Header astrometry aligns the optical frames. Small corrections based on matched stars bring UV features into registration with the optical images.

Display gains follow the approximate sky subtraction. F438W, F555W and F814W set the main optical colour and brightness. F275W and F336W emphasize hot stars in violet and blue. Outliers without support in neighbouring bands are suppressed within their own exposures. Local contrast and a nonlinear stretch help distinguish the dust lanes and faint outskirts. The second rendering uses a slightly cooler balance, softens faint grain and increases contrast across the dust lanes. The five 16-bit grayscale layers have their own asinh stretch. Grain, colour around bright stars and some residual detector defects can remain. Use calibrated FITS for photometry.

Private workflow runs `tools/combine_134135_laptop.py 134 --v2 --project --export`.

## Reference

[Small but significant, ESA/Hubble potw1732a](https://esahubble.org/images/potw1732a/) by ESA/Hubble & NASA. The published image provided framing and comparison only.
