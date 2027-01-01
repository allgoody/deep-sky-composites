# DS-509 · G11.2-0.3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

The **728 × 728 px** RGB16 image `chandra-only.png` shows the X-rays of G11.2-0.3. Six Chandra ACIS-S3 pointings from 2000 and 2013 cover the shell and pulsar. Combining epochs can soften changes in the pulsar nebula. North is up. Sampling is 0.492 arcsec per pixel on a tangent plane.

An earlier view of this object combined Chandra with other surveys. It was withdrawn on 2027-01-01 because it contained Digitized Sky Survey data, which are not free for commercial use. This image contains Chandra data only.

## Credit

> NASA/CXC. Processing: Mind Margins.

Our processing is [CC0](../../LICENSE.md).

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published image of G11.2-0.3](https://chandra.harvard.edu/photo/2016/g11/) credited to NASA/CXC/NCSU/K. Borkowski et al. and DSS. It supplies no pixels to this image.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 780 | 2000-08-06 | 7 | 19,743.6 |
| 14830 | 2013-05-25 | 7 | 58,237.5 |
| 14831 | 2013-05-05 | 7 | 173,023.7 |
| 14832 | 2013-05-26 | 7 | 63,233.6 |
| 15652 | 2013-09-07 | 7 | 47,932.7 |
| 16323 | 2013-09-08 | 7 | 45,760.6 |

## Display method

The ACIS energy windows are 690–1240, 1240–1660, 1660–2100, 2100–3050, 3050–7400 eV, lower endpoint included. Counts in the final display crop in this order are 222,315, 593,854, 678,319, 331,009, 182,814.

The warm shell contrasts with the higher-energy inner region. Violet and cyan distinguish parts of the diffuse nebula with different fractions of hard 3.05–7.4 keV counts.

Empirical per-band factors match mean count rates over common bright, exposed areas to ObsID 14831. The display smooths summed counts and geometric support at matched Gaussian scales from 1.02 to 30.4 pixels. Local agreement between alternating observation groups and Poisson significance weight the detail retained at each scale. Separate adaptive smoothing of the energy channels, background floors, ratio stretching, inverse hyperbolic sine luminance compression and highlight roll-off limit noise and retain contrast.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every exported sky position has ACIS coverage.

The display lacks calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

## Reproduction

The recipe is `tools/combine_week4_498_503_509.py`, slot 509. It builds this view from the Chandra event lists alone. The same run also reads the survey files of the withdrawn view.
