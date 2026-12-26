# Blinking Planetary – NGC 6826

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [blinking-planetary-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.47.0/blinking-planetary-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Hubble WFPC2 Planetary Camera, programme 6117 visit 02, 27 January 1996. Four calibrated HST DRZ products from MAST. The wavelength-ordered display uses [O III] F502N (100 s) as turquoise green supplying blue and most green, [O I] F631N (1200 s) as amber, [N II] F658N (1200 s) as orange-red and [S II] F673N (1100 s) as red. The star and outer knots appear warmer than in the published rendition. These are display colours, not spectrophotometry.

The 709 × 723 RGB16 master and four single-channel 16-bit display layers use 0.04554 arcsec pixels at a 31.2° orientation. WCS registration places the central star within 0.6 px across bands. The frame excludes the outer detector margin. Each band uses its own weight map and neighbours to suppress positive outliers and smooth the lowest signal. White in the separate masks marks candidate hits or low support below 1.5% nominal weight, including 25,924 faint F631N samples. Rejected samples lie within four pixels of retained measurements. The short F502N observation carries more noise. Adaptive smoothing, nonlinear stretches, local contrast and soft highlight compression preserve the shell and bright nucleus. The official image is for comparison only.

Run `python -I tools/combine_blinkingplanetary_laptop.py --reproject --export` from the workshop after restoring the four FITS inputs and published JPEG to `objects/blinking-planetary/hubble/src-images/`. See `provenance.json` and `inputs-sha256.json` there. Outputs are under `hubble/out/`.

[ESA/Hubble reference](https://esahubble.org/images/opo9738d/). Credit Bruce Balick and Jason Alexander (University of Washington), Arsen Hajian (U.S. Naval Observatory), Yervant Terzian (Cornell University), Mario Perinotto (University of Florence, Italy), Patrizio Patriarchi (Arcetri Observatory, Italy) and NASA / ESA.
