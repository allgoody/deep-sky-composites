# NGC 4374 (M84) – core detail

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4374-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.50.0/ngc-4374-hubble-layers.zip) (4 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a three-band control without the 1994 exposure.

The 636 × 676 px RGB16 image shows M84’s inner dust lanes at 0.04554 arcsec per pixel. The field follows [ESA/Hubble potw1522a](https://esahubble.org/images/potw1522a/), credit ESA/Hubble & NASA. Its reference image was used for visual comparison only.

## Measurements and coverage

Hubble WFPC2/PC recorded F547M (1,200 s), F658N (2,600 s) and F814W (520 s) on 4 March 1996 in programme 6094, visit 01. The fourth filter, F702W (280 s), comes from 4 April 1994, programme 5476 visit 4P under M84’s alias 3C 272.1. The MAST drizzle products were projected by WCS and aligned to the F814W dust structures using small rotation and translation corrections. The older pointing required a shift of about 60 × 22 pixels and correlated at 0.96 in the central high-pass image after alignment. Differences in epoch, resolution and exposure depth can affect compact sources.

White in each filter mask indicates excluded samples. The F547M and F658N masks are clear. One weak F814W sample is estimated from supported neighbours for display. The registered F702W footprint supports 89.05% of the crop, with 47,071 excluded pixels. The three original bands supply the rest. The 636 × 676 px control `three-band.png` omits F702W altogether. Grayscale 16-bit display layers retain zeros at missing samples.

## Rendering and recovery

F547M and F814W anchor brightness and cool-to-warm colour. F658N adds restrained red emphasis and the earlier F702W image contributes up to 22% of local brightness. Weighted smoothing, local contrast and a nonlinear stretch bring out the dust. This is a display image, unsuitable for flux or variability measurements.

Restore the three 1996 FITS files in `hubble/src-images/` and the 1994 FITS file in its `supplement/` subfolder using the corresponding provenance and SHA-256 records. From the workshop root run `python -I tools/combine_week2_275_279.py 275 --stage --force --render --export`. Outputs are in `hubble/out/`.
