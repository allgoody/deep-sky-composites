# DS-521 · MSH 11-62

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [msh-11-62-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.104.0/msh-11-62-chandra-layers.zip) (11 MB). 5 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. Includes a [786 × 630 px native detail](auxiliary/chandra-detail.png).

The **1,712 × 1,712 px** RGB16 master `chandra-5-bands.png` and **786 × 630 px** X-ray companion `chandra-detail.png` share a rotated tangent plane at 0.492 arcsec per pixel. Nine ACIS pointings show a central blue arc of harder X-rays against a field of softer red and amber emission. The detail isolates the arc at native sampling.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2014/msh11g327/) credited to NASA/CXC/SAO/P. Slane et al. We isolate the left panel of the CXC pair. Registration of point sources indicates a rotation by 24.2° counterclockwise from north-up. The events are binned directly on this rotated grid, providing full detector coverage. The comparison uses a crop of 688 × 688 px to approximate the same angular scale. The reference supplies no pixels to the renders.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 2782 | 2002-04-08 | 7 | 49,487.3 |
| 14822 | 2013-11-03 | 0, 1, 2, 3 | 51,534.2 |
| 14823 | 2013-11-10 | 0, 1, 2, 3 | 67,027.4 |
| 14824 | 2013-11-04 | 0, 1, 2, 3 | 74,104.0 |
| 16496 | 2013-10-31 | 0, 1, 2 | 65,631.6 |
| 16497 | 2013-10-28 | 0, 1, 2, 3 | 37,595.1 |
| 16512 | 2013-11-13 | 0, 1, 2, 3 | 63,444.5 |
| 16541 | 2014-01-21 | 0, 1, 2, 3 | 29,199.8 |
| 16566 | 2014-02-15 | 0, 1, 2, 3 | 34,633.5 |

## Display method

The ACIS energy windows are 460–900, 900–1200, 1200–1550, 1550–2250, 2250–7000 eV, lower endpoint included. Counts in the final display crop in this order are 53,785, 89,747, 97,255, 96,785, 192,053. The supporting view starts at pixel (623, 619) in the master, counting from (0, 0) in the upper left.

Empirical per-band factors match the mean rates in the well-exposed overlap of ObsID 2782 and the combined ACIS-I data. The processing record lists the factors. A local count cap limits spill from bright compact sources into the diffuse colour estimates. The luminance blends 3.6 and 11.8 pixel Gaussian scales according to local intensity. A separate local excess at a 1.67 pixel scale retains compact peaks.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every exported sky position has ACIS coverage. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and its subdirectories for supplement. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_521_527_533.py 521 --prepare --force --export
