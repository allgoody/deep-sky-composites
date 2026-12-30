# DS-509 · G11.2-0.3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g11-2-0-3-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.103.0/g11-2-0-3-chandra-layers.zip) (5 MB). 7 grayscale layers, 0 masks, measured-only control, source checksums and processing notes. Includes a [728 × 728 px ACIS only](auxiliary/chandra-only.png).

The **728 × 728 px** RGB16 master `chandra-multi.png` and **728 × 728 px** X-ray companion `chandra-only.png` share a north-up tangent plane at 0.492 arcsec per pixel. Six Chandra ACIS-S3 pointings from 2000 and 2013 cover the shell and pulsar. Combining epochs can soften changes in the pulsar nebula.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2016/g11/) credited to NASA/CXC/NCSU/K. Borkowski et al. and DSS. The comparison uses a centred crop of 572 × 572 px to approximate the same angular scale. The reference supplies no pixels to the renders.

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

DSS2 red and 2MASS J via CDS HiPS supply stellar context. The companion isolates the X-rays. Empirical per-band factors match mean count rates over common bright, exposed areas to ObsID 14831. The processing record lists each multiplier. The display smooths summed counts and geometric support at matched Gaussian scales from 1.02 to 30.4 pixels. Local agreement between alternating observation groups and Poisson significance weight the detail retained at each scale. Separate adaptive smoothing of the energy channels, background floors, ratio stretching, inverse hyperbolic sine luminance compression and highlight roll-off limit noise and retain contrast.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every exported sky position has ACIS coverage. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and its subdirectories for supplement, dss and 2mass. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_498_503_509.py 509 --prepare --force --export
