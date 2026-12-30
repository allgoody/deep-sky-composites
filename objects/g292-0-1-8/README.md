# DS-462 · G292.0+1.8

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g292-0-1-8-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.102.0/g292-0-1-8-chandra-layers.zip) (12 MB). 5 grayscale layers, 0 masks, measured-only control, source checksums and processing notes.

The **1,312 × 1,312 px** RGB16 master combines three 2006 Chandra ACIS-I observations at different roll angles. Five X-ray windows reveal the shell, narrow ridges and hard pulsar nebula.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2007/g292/) credited to NASA/CXC/Penn State/S. Park et al. for X-rays and Palomar Observatory DSS for optical. This rendition uses X-rays alone. No comparison pixels enter the render.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 6677 | 2006-10-16 | 0, 1, 2, 3 | 159,130.2 |
| 6679 | 2006-10-03 | 0, 1, 2, 3 | 153,959.8 |
| 6680 | 2006-09-13 | 0, 1, 2, 3 | 40,994.2 |

## Display method

Native X and Y coordinates were projected onto a north-up tangent plane at 0.492 arcsec per pixel. The ACIS energy windows are 450–910, 910–1210, 1210–1660, 1660–2100, 2100–7000 eV, lower endpoint included. Counts in the final display crop in this order are 1,948,764, 4,083,957, 3,094,151, 847,098, 586,952.

The five channels progress from red through amber, green, blue and violet. Detector gaps move between pointings. The straight upper-right shell edge crosses the projected detector boundaries and remains within coverage.

The display smooths summed counts and geometric support at matched Gaussian scales from 1.02 to 30.4 pixels. Local agreement between observations and Poisson significance weight the detail retained at each scale. Separate adaptive smoothing of the energy channels, background floors, ratio stretching, an inverse hyperbolic sine luminance stretch and highlight compression limit noise and retain contrast.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every exported sky position has ACIS coverage. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and the following subdirectories — supplement. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_462_467_473.py 462 --prepare --force --export
