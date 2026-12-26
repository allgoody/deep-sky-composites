# Cosmic Keyhole (NGC 1999)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [cosmic-keyhole-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.53.0/cosmic-keyhole-hubble-layers.zip) (23 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks, detail and measured-only control.

The dark opening in the reflection nebula lies beside the bright star. This 1,510 × 1,630 px RGB16 detail covers approximately 69 × 74 arcseconds at 0.045524 arcsec per output pixel. The crop excludes most of the joins between detectors. Native detector sampling varies across the mosaic.

## Data and rendering

The three Hubble WFPC2 mosaics from MAST are from programme 8548 visit 01 on 21 January 2000. North and south pointings supply 920 seconds in each of F450W, F555W and F675W. The two shorter filters supply cool light around the star. The longer filter emphasizes warmer material farther out. The display also uses brightness-dependent colour weighting, a nonlinear stretch, local contrast and smoothing in the shadows.

[ESA/Hubble comparison potw2243a](https://esahubble.org/images/potw2243a/) by ESA/Hubble & NASA, ESO, K. Noll covers a wider field with additional VLT Survey Telescope data. The comparison provided framing only. The composite uses Hubble observations exclusively. Faint red features and outer colours can therefore differ.

## Saturation and coverage

The star saturated the detector. The F450W quality arrays u5lp0107r and u5lp010dr independently flag saturation in the stellar image using [WFPC2 data quality flag 8](https://www.stsci.edu/hst/wfpc2/Wfpc2_dhb/wfpc2_ch34.html). In the central bleed trail, 60 pixels have no usable signal in any filter. These are flat white for display and separately marked in `display-clip.png`. They do not measure the star's shape or brightness.

White in each filter mask marks missing or low support. The layers show the observations before correction, with masked samples black. The primary uses the available bands and nearby colour information where coverage is partial. A narrow horizontal streak near the star is reduced using same-filter measurements from the two neighbouring shoulders. The bleed mask marks 5,723 positions. Residual charge trails may be visible. Diagonal diffraction spikes were retained.

The 1,510 × 1,630 px measured-only control excludes the streak correction and shows all 861 positions with any incomplete band in black. These images are for visual review. Use the original calibrated data for measurements.
