# DS-552 · W28

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [w28-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.105.0/w28-chandra-layers.zip) (48 MB). 9 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. Includes a [976 × 3,012 px ACIS only](auxiliary/chandra-only.png).

The **2,000 × 2,000 px** RGB16 master `chandra-multi.png` comes with a **976 × 3012 px** X-ray companion `chandra-only.png`. The master covers 50 arcminutes on a north-up 1.5 arcsec grid. The separate Chandra strip shows the central region at 0.492 arcsec sampling, rotated 11.68° counterclockwise from north-up. The Chandra data cover only part of W28 and contribute solely to the strip.

## Data and comparison

NASA/CXC Chandra ACIS level 2 event lists via NASA HEASARC. Processing by Mind Margins. Input hashes, energy units, chip good-time intervals and celestial coordinates were checked on 2026-12-30. [Published comparison](https://chandra.harvard.edu/photo/2008/w28/) credited to NASA/CXC/HSC/J. Keohane et al., NASA/ROSAT, NOAO/CTIO/P.F. Winkler et al. and NSF/NRAO/VLA/G. Dubner et al. The comparison uses the wide left panel. The comparison uses a crop of 730 × 730 px from the release. The reference supplies no pixels to the renders.

| ObsID | UTC date | CCD IDs | Longest selected CCD exposure (s) |
|---|---|---|---:|
| 2828 | 2002-10-12 | 6, 7, 8 | 88,989.9 |

## Display method

The ACIS energy windows are 360–640, 640–910, 910–1210, 1210–1700, 1700–4800 eV, lower endpoint included. Counts in the final display crop in this order are 18,393, 133,191, 159,232, 126,140, 93,745. 

The wide view uses DSS2 blue and red plates for stars, the MeerKAT SMGPS 1.36 GHz mosaic (S. Goedhart et al. 2024, SARAO, [data](https://doi.org/10.48479/3wfd-e270)) for the gold shell, and ROSAT All-Sky Survey broad and hard band maps in blue. The ROSAT blend uses the local exposure map to approximate relative brightness. The optical and ROSAT maps come via HiPS. The separate ACIS strip uses CCDs 6, 7 and 8. Display gains for each outer chip use five energy ratios measured in adjacent 42-row windows relative to the central S3 detector. Response differences can remain at chip boundaries. Diffuse brightness blends 11 and 16 pixel Gaussian scales while compact peaks use 1.8 and 4 pixel scales. The hue depends on the fractions of photons in 640–910 eV and 1210–4800 eV. The control images, mask and ACIS layers all match the strip. The wide layers match the master and use wide_wcs directly. Apply crop_xywh to the working WCS only for the strip.

The geometric live map uses per-chip exposure seconds, the chip-to-sky transform, displacements from occupied frames and a detector occupancy check. Every position in the exported ACIS view has some geometric coverage. The exposure image scales geometric support to its peak. These displays lack calibrated effective-area, PSF and vignetting corrections. Use the original data for analysis.

The monochrome layers retain separately scaled display signals. The measured-only control applies independent logarithmic stretches to three groups of unsmoothed ACIS counts. The processing record preserves input hashes, geometry, event totals and crop coordinates. The image-dimensions CSV records all exported image sizes.

## Reproduction

Restore the raw files and source ledgers in `chandra/src-images` and its subdirectories for rass, dss and meerkat-wide. Keep `official.jpg` and its source JSON for comparison. From the workshop root run

    python.exe -I tools/combine_week4_546_551_552.py 552 --prepare --force --export
