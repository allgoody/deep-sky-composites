# DS-527 · G352.7-0.1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

The **800 × 800 px** RGB16 image `chandra-only.png` shows the X-rays of G352.7-0.1 from Chandra ACIS-S3. North is up. Sampling is 0.492 arcsec per pixel on a tangent plane.

An earlier view of this object combined Chandra with other surveys. It was withdrawn on 2027-01-01 because it contained Digitized Sky Survey and MeerKAT data, which are not free for commercial use. This image contains Chandra data only.

## Credit

> NASA/CXC. Processing: Mind Margins.

Our processing is [CC0](../../LICENSE.md).

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published image of G352.7-0.1](https://chandra.harvard.edu/photo/2014/g352/) credited to NASA/CXC/Morehead State Univ/T. Pannuti et al., DSS, NASA/JPL-Caltech and NRAO/VLA/Argentinian Institute of Radioastronomy/G. Dubner. It supplies no pixels to this image.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 4652 | 2004-10-06 | 7 | 44,583.4 |

## Display method

The ACIS energy windows are 1180–1730, 1730–2100, 2100–2600, 2600–3500, 3500–7100 eV, lower endpoint included.

The ACIS surface brightness estimate blends 6.6 and 11 pixel Gaussian scales. Compact peaks use a narrower 1.35 pixel kernel. Faint colour variations are smoothed more strongly to limit counting noise.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Positions outside chip coverage are set to zero.

The display lacks calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

## Reproduction

The recipe is `tools/combine_week4_521_527_533.py`, slot 527. It builds this view from the Chandra event lists alone. The same run also reads the survey files of the withdrawn view.
