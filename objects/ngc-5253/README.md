# NGC 5253

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-5253-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.85.0/ngc-5253-hubble-layers.zip) (143 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

Week 3 · DS-347 · Hubble ACS/WFC

NASA/ESA Hubble Space Telescope. GO 10765, PI Andreas Zezas. Calibrated ACS/WFC drizzled products from MAST.

I mapped F435W, F555W and F814W to blue, green and red. The stretch uses separate background estimates for the footprints and their overlap, then compresses excess green in bright knots. A soft highlight rolloff retains structure in the luminous centre. The reconstruction downweights faint noise and flags discrepant pixels and a bright star's readout streak. The white outlier masks record these exclusions. Local same-band smoothing supports the display at rejected samples. Some diffraction, bright-star residuals and small background differences remain.

The [potw1248a comparison](https://esahubble.org/images/potw1248a/) is credited to ESA/Hubble & NASA Acknowledgement: N. Sulzenauer. It supplies no image values to the composite. The paired preview shows our result at left and the published view at right.

## hubble-3-filters.png · 5352 × 2560 px

16-bit RGB PNG at 0.05 arcsec per pixel. The unsupported masks show missing or rejected samples in white. The corresponding measured-only control excludes 136,098 pixels without complete band coverage. Of these, 1,143 lack a measurement in every band.

| Band | Science products | Excluded pixels |
| --- | --- | ---: |
| F435W | [hst_10765_01_acs_wfc_f435w_j9k501_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10765_01_acs_wfc_f435w_j9k501_drc.fits) | 39,913 |
| F555W | [hst_10765_01_acs_wfc_f555w_j9k501_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10765_01_acs_wfc_f555w_j9k501_drc.fits) | 40,054 |
| F814W | [hst_10765_01_acs_wfc_f814w_j9k501_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10765_01_acs_wfc_f814w_j9k501_drc.fits) | 64,792 |

SHA-256 `e064e6a267261874617568f1cf600e6226ce166c3e682baa7bdc0dd2fbc20e71`

## Reproduction

Run `tools/combine_week3_347_354_384.py 347 --stage --prepare --render --export` from the workshop root with the archived science inputs restored. The input manifests identify each archive product and hash. The registration and levels files describe the geometry and stretches. The layers are individually stretched 16-bit display images. Use the original FITS files for photometry.
