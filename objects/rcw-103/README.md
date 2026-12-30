# DS-503 · RCW 103

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [rcw-103-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.103.0/rcw-103-chandra-layers.zip) (22 MB). 7 grayscale layers, 0 masks, measured-only control, source checksums and processing notes. Includes a [1,600 × 1,600 px ACIS only](auxiliary/chandra-only.png).

The **1,600 × 1,600 px** RGB16 master `chandra-multi.png` and **1,600 × 1,600 px** X-ray companion `chandra-only.png` share a north-up tangent plane at 0.492 arcsec per pixel. Four Chandra ACIS-I observations span 1999–2015. The central source is variable. Combining epochs averages its appearance.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2016/rcw103/) credited to NASA/CXC/University of Amsterdam/N. Rea et al. and DSS. The comparison uses a centred crop of 472 × 472 px to approximate the same angular scale. The reference supplies no pixels to the renders.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 123 | 1999-09-26 | 0, 1, 2, 3 | 13,772.7 |
| 11823 | 2010-06-01 | 0, 1, 2, 3 | 62,481.0 |
| 12224 | 2010-06-27 | 0, 1, 2, 3 | 17,824.6 |
| 17460 | 2015-01-13 | 0, 1, 2, 3 | 24,759.1 |

## Display method

The ACIS energy windows are 490–870, 870–1160, 1160–1460, 1460–1960, 1960–5800 eV, lower endpoint included. Counts in the final display crop in this order are 561,864, 1,190,159, 847,539, 440,207, 154,870.

Soft X-rays appear in reds and amber, higher energies in turquoise and blue. The stellar field gives the remnant context in a tighter frame than the release.

DSS2 red and 2MASS J via CDS HiPS supply stellar context. The companion isolates the X-rays. Empirical per-band factors match mean count rates over common bright, exposed areas to ObsID 11823. The processing record lists each multiplier. The display smooths summed counts and geometric support at matched Gaussian scales from 1.02 to 30.4 pixels. Local agreement between alternating observation groups and Poisson significance weight the detail retained at each scale. Separate adaptive smoothing of the energy channels, background floors, ratio stretching, inverse hyperbolic sine luminance compression and highlight roll-off limit noise and retain contrast.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every exported sky position has ACIS coverage. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and its subdirectories for supplement, dss and 2mass. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_498_503_509.py 503 --prepare --force --export
