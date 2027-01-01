# DS-499 · HFF AS1063 parallel field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hff-as1063-parallel-field-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.94.0/hff-as1063-parallel-field-hubble-layers.zip) (62 MB). 7 grayscale layers, 17 masks, measured-only control, source checksums and processing notes. Includes a [958 × 820 px native detail](auxiliary/hubble-7-filters-detail.png).

Hubble observed this parallel field beside Abell S1063 during the [Frontier Fields programme](https://archive.stsci.edu/prepds/frontier/). It covers the neighbouring sky outside the primary cluster pointing. The seven version 1.0 science mosaics and paired weight maps combine ACS/WFC epoch 2 with WFC3/IR epoch 1. The RGB16 master measures **2,058 × 2,306 px**. The **958 × 820 px** detail starts at pixel (1100, 0) from the top left of the master, counting from zero. It reproduces the original RGB16 samples exactly. The detail has 2,238 pixels missing at least one of the seven bands.

The F105W, F140W and F160W science and weight files have stale internal FITS checksum metadata with DATASUM recorded as zero. Independent archive retrievals matched the local SHA-256 digests. The original files are preserved unchanged.

A narrow diagonal streak crosses all three ACS inputs near the lower left. For the colour rendering only, we subtract a smooth additive profile fitted at 100-pixel intervals. We exclude compact infrared sources and estimate the baseline on either side. White pixels in the three streak masks show where a positive profile was subtracted. The processing record supplies the cross-sections and fitted centres. The grayscale layers and the measured-only control retain the original streak. Weak residuals can remain.

## Framing and colour

The recipe verifies the rectified TAN grids, then rotates and crops with bilinear sampling at the original scale of 0.06000 arcsec per pixel. The angle from the output x-axis to its representation in the north-up array is -7.298° clockwise. Processing records contain the exact affine transforms. Source patterns in F814W establish the comparison orientation. Only Hubble science samples contribute to the rendering.

The rendering uses inverse sensitivity and pivot wavelength for relative colour scaling, then subtracts a robust background. F435W and F606W contribute blue. F606W, F814W and F105W supply green. F814W and the four infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement retain structure in the brighter galaxies.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F435W | 100.000% | 0 | 0 |
| F606W | 100.000% | 0 | 0 |
| F814W | 100.000% | 0 | 0 |
| F105W | 99.907% | 4,417 | 0 |
| F125W | 99.942% | 2,753 | 4 |
| F140W | 99.887% | 5,364 | 0 |
| F160W | 99.955% | 2,136 | 0 |

Support requires finite measurements and finite positive weight across the interpolation footprint. The recipe tests for isolated spikes against neighbouring bands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 5,808 positions with incomplete coverage and omits the display enhancements. Every output pixel has at least 3 measured filters. At incomplete positions only, the display borrows the nearest available band in wavelength order, scaled to local colour. Small offsets between epochs, stellar spikes and isolated residual hits can remain. This visual rendering is unsuitable for photometry.

## Credits and comparison

NASA/ESA HST, ACS/WFC, WFC3/IR and the Frontier Fields team. Data from the Mikulski Archive for Space Telescopes at STScI. [ESA/Hubble comparison](https://esahubble.org/images/heic1615b/) by NASA, ESA and J. Lotz (STScI).

## Reproduction

Restore the seven DRZ mosaics and seven WHT files, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_494_499_554.py 499 --render --export

## Licence of this image

This image uses [Frontier Fields](https://archive.stsci.edu/prepds/frontier/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; HST Frontier Fields team, PI J. Lotz; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
