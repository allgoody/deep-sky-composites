# DS-533 · DEM L241

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

The **650 × 800 px** RGB16 image `chandra-only.png` shows the X-ray emission of DEM L241 from two Chandra ACIS-S3 exposures. Amber marks higher fractions of soft 0.37–0.98 keV photons and blue marks higher fractions of harder 1.32–6 keV photons. North is up. Sampling is 0.492 arcsec per pixel on a tangent plane.

An earlier view of this object combined Chandra with other surveys. It was withdrawn on 2027-01-01 because it contained Digitized Sky Survey data, which are not free for commercial use. This image contains Chandra data only.

## Credit

> NASA/CXC. Processing: Mind Margins.

Our processing is [CC0](../../LICENSE.md).

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published image of DEM L241](https://chandra.harvard.edu/photo/2014/deml241/) credited to NASA/CXC/SAO/F. Seward et al., NOAO/CTIO/MCELS and DSS. It supplies no pixels to this image.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 12675 | 2011-02-07 | 7 | 23,750.3 |
| 13226 | 2011-02-08 | 7 | 22,409.8 |

## Display method

The ACIS energy windows are 370–700, 700–980, 980–1320, 1320–2000, 2000–6000 eV, lower endpoint included.

The smooth nebular estimate caps the contribution of the bright compact source at two counts per native pixel. The compact contribution uses all counts. The ACIS surface brightness estimate blends 6.6 and 11 pixel Gaussian scales. Compact peaks use a narrower 1.35 pixel kernel. Faint colour variations are smoothed more strongly to limit counting noise.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Positions outside chip coverage are set to zero.

The display lacks calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

## Reproduction

The recipe is `tools/combine_week4_521_527_533.py`, slot 533. It builds this view from the Chandra event lists alone. The same run also reads the survey files of the withdrawn view.
