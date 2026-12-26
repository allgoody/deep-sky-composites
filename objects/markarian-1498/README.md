# Markarian 1498

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [markarian-1498-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.55.0/markarian-1498-hubble-layers.zip) (10 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This 1,257 × 1,242 px RGB16 portrait shows a bright galaxy and extended filaments of ionized gas on both sides of the nucleus. It follows the field and orientation of [Hubble image heic1507g](https://esahubble.org/images/heic1507g/) by NASA, ESA and W. Keel (University of Alabama, USA). All composite pixels come from Hubble science observations in MAST.

## Observations

Programme 12525 observed MKN-1498 on 18 May 2012. The ACS/WFC FR551N and FR716N ramp filters sample redshifted [O III] and the H-alpha blend, respectively. Their images come from Hubble Advanced Products skycell p2387x15y02. WFC3/UVIS visit 07 F621M and F763M supply the continuum. Positions of the nucleus and two field stars refine registration after weighted reprojection to 0.03962 arcsec per pixel.

## Display and masks

A nonlinear continuum stretch and local contrast enhancement retain the faint outer galaxy. The display emphasizes excess emission over the continuum in green for FR551N and warmer tones for FR716N. Cross-band weighting reduces isolated noise and may attenuate some faint line emission. The colour ratios are illustrative and cannot measure line fluxes. Some small residual detector specks and diffraction features remain.

All four bands have weight throughout the image, so their four missing-data masks are black. White in the F621M and F763M outlier masks marks 3,230 and 2,808 samples respectively where a cross-band limit suppresses isolated sharp spikes before smoothing. The four individually stretched monochrome layers retain the original registered signals before this correction.
