# DS-552 · W28

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

The **976 × 3,012 px** RGB16 image `chandra-only.png` shows the part of W28 that Chandra observed. Sampling is 0.492 arcsec per pixel and the strip is rotated 11.68° counterclockwise from north-up. The supernova remnant extends beyond this field.

An earlier view of this object combined Chandra with other surveys. It was withdrawn on 2027-01-01 because it contained Digitized Sky Survey and MeerKAT data, which are not free for commercial use. This image contains Chandra data only.

## Credit

> NASA/CXC. Processing: Mind Margins.

Our processing is [CC0](../../LICENSE.md).

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published image of W28](https://chandra.harvard.edu/photo/2008/w28/) credited to NASA/CXC/HSC/J. Keohane et al., NASA/ROSAT, NOAO/CTIO/P.F. Winkler et al. and NSF/NRAO/VLA/G. Dubner et al. It supplies no pixels to this image.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 2828 | 2002-10-12 | 6, 7, 8 | 88,989.9 |

## Display method

The ACIS energy windows are 360–640, 640–910, 910–1210, 1210–1700, 1700–4800 eV, lower endpoint included. Counts in the final display crop in this order are 18,393, 133,191, 159,232, 126,140, 93,745.

The strip uses CCDs 6, 7 and 8. Display gains for each outer chip use five energy ratios measured in adjacent 42-row windows relative to the central S3 detector. Response differences can remain at chip boundaries. Diffuse brightness blends 11 and 16 pixel Gaussian scales while compact peaks use 1.8 and 4 pixel scales. The hue depends on the fractions of photons in 640–910 eV and 1210–4800 eV.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every position in the image has some geometric coverage.

The display lacks calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

## Reproduction

The recipe is `tools/combine_week4_546_551_552.py`, slot 552. It builds this view from the Chandra event lists alone. The same run also reads the survey files of the withdrawn view.
