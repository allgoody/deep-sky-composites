# DS-438 · MSH 15-52

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [msh-15-52-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.101.0/msh-15-52-chandra-layers.zip) (12 MB). 3 grayscale layers, 1 masks, measured-only control, source checksums and processing notes. Includes a [920 × 810 px native detail](auxiliary/chandra-3-bands-detail.png).

The **1,510 × 1,990 px** RGB16 master uses 0.492 arcsec ACIS pixels. The central pulsar, jet and northern knots share a single sky grid. The 920 × 810 px detail copies native pixels from (200, 850) in the finished image. Combining data across years averages variable structures.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2023/msh1552/) credited to Chandra NASA/CXC/Stanford Univ./R. Romani et al., IXPE NASA/MSFC, infrared NASA/JPL-Caltech/DECaPS, processing NASA/CXC/SAO/J. Schmidt. No comparison pixels enter the X-ray render.

Five ACIS-I observations cover the pulsar and two S3 pointings add the northern RCW 89 field. The published composite combines ten ACIS pointings with IXPE and infrared. For the display only, the ACIS-S3 counts in ascending energy order use empirical multipliers of 0.60, 0.69, 0.80 for 5562 and 0.57, 0.66, 0.74 for 9138, estimated from overlapping diffuse regions measured in 33-pixel boxes. The measured-only control retains the original counts.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 754 | 2000-08-14 | 0, 1, 2, 3 | 19,035.9 |
| 5534 | 2004-12-28 | 0, 1, 2, 3 | 49,493.2 |
| 5535 | 2005-02-07 | 0, 1, 2, 3 | 42,589.8 |
| 5562 | 2004-12-31 | 7 | 29,575.1 |
| 6116 | 2005-04-29 | 0, 1, 2, 3 | 47,051.0 |
| 6117 | 2005-10-18 | 0, 1, 2, 3 | 45,562.9 |
| 9138 | 2008-06-19 | 7 | 58,984.3 |

## Display method

Native X and Y coordinates were projected through the event WCS onto a common tangent plane. Events were counted once per band in intervals 500–1500, 1500–2500, 2500–7500 eV, lower endpoint included. The soft, middle and hard contributions run from warm to cool. Counts within the finished field in that order are 926,925, 726,450, 785,319.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check for dead rows and columns. The display applies adaptive Gaussian smoothing to counts and geometric seconds with matching kernels before division. Per-band background floors suppress faint counting noise. The recipe applies asinh stretches, colour separation and a soft highlight shoulder. Use the original events for analysis. This is a count image for display with approximate geometric support. It lacks calibrated effective-area, PSF and vignetting corrections. Faint structure and field-edge brightness are uncertain.

The three monochrome layers retain the display band signals. The measured-only control uses unsmoothed counts with independent logarithmic stretches. The exposure image is scaled to the peak geometric livetime. Unsupported sky is white in the mask. There are 0 unsupported positions. The processing record preserves geometry, input hashes, fit residuals, exposure ranges, full-grid event totals and crop coordinates.

## Reproduction

Restore the event files and input hash ledgers in `chandra/src-images` and its supplement folder where applicable. Keep `official.jpg` and its source JSON available for comparison. From the workshop root run

    python.exe -I tools/combine_week4_432_438_440.py 438 --prepare --force --export

