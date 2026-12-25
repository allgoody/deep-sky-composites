# NGC 5972

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5972-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.28.0/ngc-5972-hubble-layers.zip) (24 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble WFC3/UVIS and ACS/WFC · 2500 × 2500 pixels · 0.03962 arcsec per pixel · 99 arcsec square

Twisting green filaments cross the stellar body of NGC 5972. The colour highlights emission from ionised gas. North is 89.8° left of vertical.

## Observations

NASA/ESA HST programme 12525, PI William Keel. See `hubble/src-images/week1-sha256.json` for the five MAST filenames and digests.

| Visit and detector | Date | Filter | Seconds | Contribution |
|---|---|---|---:|---|
| 09 WFC3/UVIS | 14 June 2012 | F621M | 1258 | Shorter-wavelength continuum |
| 09 WFC3/UVIS | 14 June 2012 | F673N | 2890 | H-alpha and [N II] emission |
| 09 WFC3/UVIS | 14 June 2012 | F763M | 1258 | Longer-wavelength continuum |
| 05 ACS/WFC | 1 July 2012 | FR505N | 2 × 1269 | [O III] emission |

The queue supplied three WFC3 products. Two calibrated ACS exposures, jbqv05ov and jbqv05ow, add the oxygen signal identified in the [Hubble release](https://science.nasa.gov/asset/hubble/ngc-5972/). Both FLC headers give WFC1-MRAMP and LRFWAVE 5156 Å. At [redshift 0.0297](https://arxiv.org/abs/1408.5159), the 5007 Å line is expected at approximately 5156 Å.

[ESA/Hubble comparison heic1507c](https://esahubble.org/images/heic1507c/), 2 April 2015. Credit NASA, ESA, W. Keel (University of Alabama, USA). The comparison JPEG does not supply image pixels.

## Processing and coverage

Run `python -I tools/combine_ngc5972_laptop.py --layers` from the workshop in the composites environment. The full-frame WFC3 images are registered by sky coordinates with drizzle weights. The two ACS exposures are reprojected from their detector coordinates with geometric distortion corrections, exposure normalization and data-quality masking. The ACS images agree to about a tenth of a pixel with one another. Cross-correlation with the WFC3 line map guides a 0.2 pixel horizontal adjustment.

The [ramp wavelength varies with position](https://hst-docs.stsci.edu/acsoam/phase-ii-program-development-and-design-issues/i-aperture-choice-and-using-orients/acs-wfc-ramp-filter-apertures). The ACS contribution is limited to a tapered central ellipse about 52 × 32 arcsec following the visible filaments. This display region covers 13% of the square and has direct support from at least one ACS exposure at 99.95% of its pixels. The FR505N layer is black outside it. The mask is a display choice. Throughput varies within it.

Instrumental hits are checked within the ACS pair and against common structure in WFC3. Local repairs use the affected filter alone, particularly along the low-weight WFC3 stripe. Faint residual grain remains. A scaled continuum estimate reduces starlight in the line maps. Oxygen contributes mainly green, with the WFC3 emission contributing warmer colours. Smoothing is strongest at low signal, and highlights roll off smoothly. The RGB16 master `hubble/out/hubble-4-filters.png`, its preview and four stretched 16-bit greyscale filter layers in `hubble/out/layers/` are for visual review. Use the FITS products for scientific measurements.
