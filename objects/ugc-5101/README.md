# UGC 5101 | DS-255

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-5101-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.46.0/ugc-5101-hubble-layers.zip) (44 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a detail and an alternate retaining the foreground star charge trail.

2940 × 2940 pixel RGB16 at 0.05 arcsec per pixel. Hubble ACS/WFC, programme 10592 visit 31, 29 January 2006. F435W combines three 480 s exposures and F814W combines two 420 s exposures. Both DRC products provide positive coverage throughout. The median relative shift from 17 strong 196-pixel phase-correlation patches was 0.16 pixel.

## Rendering

The pipeline resamples the two calibrated science arrays to a common field using their WCS and weights. F435W and F814W give blue and red, with a blended green channel. Asinh scaling, a soft highlight shoulder, local contrast and faint colour averaging reveal the low surface brightness tidal envelope. This is a display rendering. The two 16-bit grayscale layers have their own tone curves.

White in the outlier masks identifies local median replacements for candidate particle hits and other outliers, including the shallow ACS detector join. The criterion checks weight and support in the second filter. Some isolated sources may be attenuated or missed. Subtle residual streaks, colour specks or a change of texture can persist near the join.

## Lower-left star

Saturation caused charge bleed along the detector columns, strongest in F814W. The primary and grayscale layers use same-band side samples for the affected narrow strips, with local smoothing. The saturated core cannot be recovered. The visible diffraction pattern comes from the data and may have breaks or colour changes near the corrected strip. White in the estimate masks marks the treated neighbourhoods. White in star-area.png bounds the resulting RGB change. The galaxy lies outside that area.

The RGB16 alternate unrepaired-star.png keeps the bleed and otherwise uses the same outlier rejection. It agrees exactly with the primary outside star-area.png. The two close-ups before.jpg and star.jpg show that star before and after the correction. The separate detail.jpg shows the galaxy and tidal structure.

## Sources

The MAST source records and SHA-256 ledger identify the two input FITS products. With both products and the reference JPEG restored, use the workshop Python -I to run combine_ugc5101.py in its original output directory with --prep --force --export.

[Published comparison, heic0810br](https://esahubble.org/images/heic0810br/). Credit NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The reference is used only for comparison.
