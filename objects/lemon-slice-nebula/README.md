# IC 3568 (Lemon Slice Nebula)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [lemon-slice-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.57.0/lemon-slice-nebula-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

This 488 × 474 px RGB16 portrait shows a bright shell, a faint surrounding halo and the central star of IC 3568. The comparison is [Hubble’s Planetary Nebula Gallery, opo9738c](https://esahubble.org/images/opo9738c/) by Howard Bond (Space Telescope Science Institute), Robin Ciardullo (Pennsylvania State University) and NASA/ESA. Only calibrated MAST observations contribute pixels.

Hubble programme 6119, visit 50 observed the nebula on 4 August 1995 with WFPC2. F555W supplies green and most of the brightness from a 15-second exposure. F814W supplies red from 50 seconds. Blue is a display mixture. The frames share a 0.04554 arcsec output grid. The stellar peaks agree within one pixel. A nonlinear stretch compresses the bright star and mild local contrast enhancement preserves shell texture. The outer halo is noisier and more strongly smoothed than the shell.

White in the two filter masks marks 3,595 F555W and 194 F814W weak or missing samples, mostly in the dark background. The display estimates those positions from nearby weighted samples in the same band. Only three isolated pixels lack both bands, shown in a separate mask. The two grayscale layers leave unsupported pixels black. The 488 × 474 px measured-only control leaves incomplete positions black. These display images are unsuitable for photometry.
