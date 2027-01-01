# DS-503 · RCW 103

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

The **1,600 × 1,600 px** RGB16 image `chandra-only.png` shows the X-rays of RCW 103. Four Chandra ACIS-I observations span 1999–2015. The central source is variable. Combining epochs averages its appearance. North is up. Sampling is 0.492 arcsec per pixel on a tangent plane.

An earlier view of this object combined Chandra with other surveys. It was withdrawn on 2027-01-01 because it contained Digitized Sky Survey data, which are not free for commercial use. This image contains Chandra data only.

## Credit

> NASA/CXC. Processing: Mind Margins.

Our processing is [CC0](../../LICENSE.md).

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published image of RCW 103](https://chandra.harvard.edu/photo/2016/rcw103/) credited to NASA/CXC/University of Amsterdam/N. Rea et al. and DSS. It supplies no pixels to this image.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 123 | 1999-09-26 | 0, 1, 2, 3 | 13,772.7 |
| 11823 | 2010-06-01 | 0, 1, 2, 3 | 62,481.0 |
| 12224 | 2010-06-27 | 0, 1, 2, 3 | 17,824.6 |
| 17460 | 2015-01-13 | 0, 1, 2, 3 | 24,759.1 |

## Display method

The ACIS energy windows are 490–870, 870–1160, 1160–1460, 1460–1960, 1960–5800 eV, lower endpoint included. Counts in the final display crop in this order are 561,864, 1,190,159, 847,539, 440,207, 154,870.

Soft X-rays appear in reds and amber, higher energies in turquoise and blue.

Empirical per-band factors match mean count rates over common bright, exposed areas to ObsID 11823. The display smooths summed counts and geometric support at matched Gaussian scales from 1.02 to 30.4 pixels. Local agreement between alternating observation groups and Poisson significance weight the detail retained at each scale. Separate adaptive smoothing of the energy channels, background floors, ratio stretching, inverse hyperbolic sine luminance compression and highlight roll-off limit noise and retain contrast.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every exported sky position has ACIS coverage.

The display lacks calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

## Reproduction

The recipe is `tools/combine_week4_498_503_509.py`, slot 503. It builds this view from the Chandra event lists alone. The same run also reads the survey files of the withdrawn view.
