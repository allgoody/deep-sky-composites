# DS-546 · G54.1+0.3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g54-1-0-3-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.105.0/g54-1-0-3-chandra-layers.zip) (5 MB). 8 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. Includes a [800 × 788 px ACIS only](auxiliary/chandra-only.png).

The **800 × 788 px** RGB16 master `chandra-multi.png` comes with a **800 × 788 px** X-ray companion `chandra-only.png`. The Spitzer dust ring surrounds a blue X-ray nebula. The second image uses a warm-to-cool energy palette to display X-rays alone over the same field. Both images use 0.246 arcsec sampling on a north-up tangent plane. This half-pixel binning makes the compact arc easier to see without increasing intrinsic detector resolution.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2010/g541/) credited to NASA/CXC/SAO/T. Temim et al. and NASA/JPL-Caltech. The comparison uses a crop of 864 × 851 px from the release. The reference supplies no pixels to the renders.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 9886 | 2008-07-08 | 7 | 65,331.7 |
| 9108 | 2008-07-10 | 7 | 34,665.8 |
| 9109 | 2008-07-12 | 7 | 162,251.9 |
| 9887 | 2008-07-15 | 7 | 24,839.8 |

## Display method

The ACIS energy windows are 700–1500, 1500–2300, 2300–3200, 3200–4500, 4500–7600 eV, lower endpoint included. Counts in the final display crop in this order are 18,830, 42,814, 29,674, 30,186, 27,256. The supporting view starts at pixel (0, 0) in the master, counting from (0, 0) in the upper left.

Four ACIS observations supply the X-rays. The brightest parts use 1.22 pixel Gaussian smoothing, increasing to 6 pixels for fainter regions. MIPSGAL 24 µm from IRSA provides red and gold dust emission, with positive coverage throughout. GLIMPSE IRAC 8 µm contributes green, while 3.6 µm supplies stellar highlights. Both IRAC channels independently measure the bright infrared source just below the pulsar. Infrared highlights are compressed where the X-ray glow peaks to preserve the central structure. The X-ray contribution tapers near the detector edge.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every position in the exported ACIS view has some geometric coverage. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and its subdirectories for supplement, mips and irac. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_546_551_552.py 546 --prepare --force --export
