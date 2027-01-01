# DS-473 · Kes 75

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [kes-75-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.102.0/kes-75-chandra-layers.zip) (3 MB). 7 grayscale layers, 3 masks, measured-only control, source checksums and processing notes. Includes a [680 × 680 px ACIS only](auxiliary/chandra-only.png).

The **680 × 680 px** RGB16 master adds optical and near-infrared stellar context to the Kes 75 shell. The accompanying **680 × 680 px** RGB16 `chandra-only.png` shows the X-rays alone.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2018/kes75/) credited to NASA/CXC/NCSU/S. Reynolds and Pan-STARRS. No comparison pixels enter the render.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 6686 | 2006-06-07 | 7 | 54,103.8 |
| 7337 | 2006-06-05 | 7 | 17,359.2 |
| 7338 | 2006-06-09 | 7 | 39,252.2 |
| 7339 | 2006-06-12 | 7 | 44,114.8 |
| 748 | 2000-10-15 | 7 | 37,278.5 |

## Display method

Native X and Y coordinates were projected onto a north-up tangent plane at 0.492 arcsec per pixel. The ACIS energy windows are 1100–1780, 1780–2250, 2250–3200, 3200–4800, 4800–7400 eV, lower endpoint included. Counts in the final display crop in this order are 51,416, 56,084, 78,844, 85,154, 46,573.

Four June 2006 ACIS-S3 exposures capture the variable pulsar. The recipe rejects the frame-transfer streak outside 12 pixels of the peak, within 2.7 pixels of the detector transfer axis. The readout mask marks 3,361 affected positions. ObsID 748 from October 2000 supplies 93,297 positions beyond the central 12 pixels where June geometric support falls below 45% of peak. The supplement-748 mask identifies those positions. Shell changes over six years and pileup at the pulsar can affect the display. The palette runs from orange and rose to violet, blue and cyan. The measured-only control retains the original June streak and omits the earlier support.

The display smooths summed counts and geometric support at matched Gaussian scales from 1.02 to 30.4 pixels. Local agreement between observations and Poisson significance weight the detail retained at each scale. Separate adaptive smoothing of the energy channels, background floors, ratio stretching, an inverse hyperbolic sine luminance stretch and highlight compression limit noise and retain contrast.

Pan-STARRS DR1 r and 2MASS J images from CDS HiPS add warm stars. The J layer also provides stronger signal at bright optical profiles with depressed centres. The J-core mask identifies 1,958 enhanced positions. J coverage is complete within the crop.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every exported sky position has ACIS coverage. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and the following subdirectories — supplement, supplement-748, ps1 and 2mass. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_462_467_473.py 473 --prepare --force --export

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). The Pan-STARRS1 and 2MASS data came through CDS HiPS copies marked [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/), which asks for a notice naming the source and licence. `auxiliary/chandra-only.png` contains Chandra data only and is not affected. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> NASA/CXC; PS1 Science Consortium and 2MASS/UMass/IPAC-Caltech/NASA/NSF, HiPS by CDS, ODbL 1.0. Processing: Mind Margins.
