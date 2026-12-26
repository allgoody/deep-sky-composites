# Egg Nebula (CRL 2688)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [egg-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.56.0/egg-nebula-hubble-layers.zip) (10 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a fully supported 378 × 379 px five-band detail and an infrared-only comparison.

The 1,668 × 1,552 px RGB16 image shows the Egg Nebula’s crossing beams, dust lanes and nested arcs. The field follows [ESA/Hubble release heic2604a](https://esahubble.org/images/heic2604a/), credited to ESA/Hubble & NASA and B. Balick (University of Washington). All image data come from calibrated Hubble programme 11580 observations in MAST.

## Field and colour

WFC3/IR visit 05 recorded F110W and F160W on 14 October 2009. They cover the entire image. Their intensity ratio separates blue scattered light from the warmer central dust and field stars. The full view uses a logarithmic stretch with local contrast enhancement, a reduction in bright-star prominence and mild smoothing of faint sky. Genuine diffraction spikes remain.

The optical exposures are smaller. WFC3/UVIS visit 01 recorded F606W, F673N and F814W on 5 August 2009. Their shared field spans 261,065 pixels (10.08%). A smooth 90-pixel taper blends optical brightness, colour and texture into the infrared view. The 378 × 379 px central detail is an exact RGB16 crop inside all five footprints. The infrared-only view is a display control.

Registered sampling is about 0.0396 arcsec per pixel. The infrared observations are intrinsically coarser at 0.128 arcsec per pixel. Compact-source fits have median residuals of about 0.46–0.66 output pixels. The two dates, instrument responses and different resolutions limit direct comparisons. Fine grain remains around the arcs. The stretch compresses the brightest highlights and the colours are unsuitable for quantitative measurements.

## Masks and layers

The five filter masks mark missing support in white. The separate optical-coverage mask marks shared optical support in white. The F673N-outliers mask shows 693 positions where the display limits strong narrowband spikes relative to the two broader optical bands. This can suppress real compact emission along with detector artefacts. Each grayscale layer retains its own stretched data before display blending or spike suppression. Pixels outside the measured footprint are black.
