# DS-533 · DEM L241

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [dem-l241-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.104.0/dem-l241-chandra-layers.zip) (16 MB). 10 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [650 × 800 px ACIS only](auxiliary/chandra-only.png).

The **1,650 × 1,650 px** RGB16 master `chandra-multi.png` and **650 × 800 px** X-ray companion `chandra-only.png` share a north-up tangent plane at 0.492 arcsec per pixel. Two Chandra ACIS-S3 exposures show a purple X-ray shell against the optical nebula. The companion isolates the X-ray emission, using amber for higher fractions of soft 0.37–0.98 keV photons and blue for higher fractions of harder 1.32–6 keV photons.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2014/deml241/) credited to NASA/CXC/SAO/F. Seward et al., NOAO/CTIO/MCELS and DSS. The comparison uses a crop of 496 × 496 px to approximate the same angular scale. The reference supplies no pixels to the renders.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 12675 | 2011-02-07 | 7 | 23,750.3 |
| 13226 | 2011-02-08 | 7 | 22,409.8 |

## Display method

The ACIS energy windows are 370–700, 700–980, 980–1320, 1320–2000, 2000–6000 eV, lower endpoint included. Counts in the final display crop in this order are 6,186, 7,890, 5,882, 6,251, 11,990. The supporting view starts at pixel (423, 483) in the master, counting from (0, 0) in the upper left.

The release comparison is rotated by about 5.7° from our north-up view. The smooth nebular estimate caps the contribution of the bright compact source at two counts per native pixel. The compact contribution uses all counts. Orange and pale rose trace the continuum-subtracted N662 Hα and N673 [S II] bands from [DeMCELS](https://datalab.noirlab.edu/data/demcels), Points et al. (2024), LMC_c48_T01, CTIO DECam via the NOIRLab Astro Data Archive. The filters also transmit nearby emission lines. The ha-padded and s2-padded masks exclude the 11,440 pixels affected by constant padding and its margin in the lower right of each image. The nebular contribution tapers within 24 pixels of the boundary. The stellar data remain available in this corner. The stellar field uses the i plane of the DECam [Legacy Surveys DR10](https://www.legacysurvey.org/acknowledgment/). The decI-limited mask flags gaps, likely saturation trails and a safety margin. DSS2 blue and red images from CDS HiPS supply measured optical context within this mask and a 24 pixel blend along its edge. Stars may show residuals from saturation or continuum subtraction. The ACIS surface brightness estimate blends 6.6 and 11 pixel Gaussian scales. Compact peaks use a narrower 1.35 pixel kernel. Faint colour variations are smoothed more strongly to limit counting noise.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. The ACIS unsupported mask marks 1,604,145 positions outside chip coverage. At these locations the X-ray layer is zero and other measured bands may remain visible in the master. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and its subdirectories for supplement, legacy, dss and demcels. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_521_527_533.py 533 --prepare --force --export
