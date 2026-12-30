# DS-527 · G352.7-0.1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g352-7-0-1-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.104.0/g352-7-0-1-chandra-layers.zip) (10 MB). 9 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. Includes a [800 × 800 px ACIS only](auxiliary/chandra-only.png).

The **1,590 × 1,590 px** RGB16 master `chandra-multi.png` and **800 × 800 px** X-ray companion `chandra-only.png` share a north-up tangent plane at 0.492 arcsec per pixel. This image combines Chandra ACIS-S3 with infrared, optical and radio imaging. The companion shows a closer view of the X-rays alone.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2014/g352/) credited to NASA/CXC/Morehead State Univ/T. Pannuti et al., DSS, NASA/JPL-Caltech and NRAO/VLA/Argentinian Institute of Radioastronomy/G. Dubner. The comparison uses a crop of 784 × 784 px to approximate the same angular scale. The reference supplies no pixels to the renders.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 4652 | 2004-10-06 | 7 | 44,583.4 |

## Display method

The ACIS energy windows are 1180–1730, 1730–2100, 2100–2600, 2600–3500, 3500–7100 eV, lower endpoint included. Counts in the final display crop in this order are 4,560, 6,199, 4,422, 3,661, 8,995. The supporting view starts at pixel (385, 421) in the master, counting from (0, 0) in the upper left.

Blue X-rays overlap a magenta radio shell from the MeerKAT SMGPS 1.36 GHz mosaic (S. Goedhart et al. 2024, SARAO, [data](https://doi.org/10.48479/3wfd-e270)). The radio intensity is moderated where strong X-rays overlap. Spitzer MIPSGAL 24 µm from IRSA supplies warm dust tones and bright infrared points. The native MG3530n005 coverage is positive throughout. The rings around bright sources are features of the infrared point spread function. DSS2 red and 2MASS J via CDS HiPS supply stellar context. The ACIS surface brightness estimate blends 6.6 and 11 pixel Gaussian scales. Compact peaks use a narrower 1.35 pixel kernel. Faint colour variations are smoothed more strongly to limit counting noise.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. The ACIS unsupported mask marks 1,399,924 positions outside chip coverage. At these locations the X-ray layer is zero and other measured bands may remain visible in the master. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and its subdirectories for mips, dss, meerkat and 2mass. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_521_527_533.py 527 --prepare --force --export
