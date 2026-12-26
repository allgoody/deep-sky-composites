# ESO 486-G021

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [eso-486-g021-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.52.0/eso-486-g021-hubble-layers.zip) (117 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks and a full-size unrepaired control.

This dwarf galaxy has an elongated central glow and scattered blue stars. Pink traces relative excess in the narrow F657N band after a broadband continuum estimate.

## Image and observations

The 3,832 × 1,916 px RGB16 master combines seven Hubble WFC3/UVIS filters. Programme 13364 visit 06 provided F275W, F336W, F438W, F555W and F814W on 6–7 September 2013. Programme 13773 visit 01 provided F547M and F657N on 30 August 2015. The grid samples 0.03962 arcsec per pixel and excludes 128 pixels from the lower edge to avoid a band of low detector support. The official image served only for comparison.

A weight-normalized transform put the frames on a common grid. Median fitted stellar residuals relative to F814W ranged from 0.11 to 0.36 pixels. The three shortest bands contribute to blue, F547M and F555W anchor the continuum, and F814W and F657N contribute to red. Local smoothing in faint regions, a nonlinear brightness stretch and highlight desaturation preserve the bright star profiles. This display colour composite combines separate epochs and does not measure line flux or variability.

## Coverage and controls

The diagonal streak near the right side is present in F555W and F814W, absent in the independent F547M frame. A local median profile along the streak estimates its additive contribution in each affected band. Subtraction tapers at the sides. The trail mask marks 52,704 affected pixels (0.72%) in white. A faint residual may remain. The 3,832 × 1,916 px unrepaired control retains the original streak.

The seven 16-bit grayscale layers show a separate asinh stretch of the observations before streak treatment. White in each filter's mask marks missing or very low support. One F547M pixel falls below the threshold and is black in the layer. The RGB uses normalized neighbourhood smoothing there. The other six bands have complete coverage.

## Provenance

Hubble data from NASA/ESA via MAST, programmes 13364 and 13773. [Comparison image potw1725a](https://esahubble.org/images/potw1725a/) credited to ESA/Hubble & NASA.
