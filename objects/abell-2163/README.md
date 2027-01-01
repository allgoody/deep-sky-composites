# DS-517 · Abell 2163

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [abell-2163-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.95.0/abell-2163-hubble-layers.zip) (123 MB). 7 grayscale layers, 14 masks, measured-only control, source checksums and processing notes. Includes a [1,400 × 1,092 px native detail](auxiliary/hubble-7-filters-detail.png).

This panorama spans the two overlapping RELICS pointings, combining programme 12253 in the optical with 14096 in the infrared. The RGB16 master measures **4,576 × 1,992 px**. The **1,400 × 1,092 px** detail starts at pixel (955, 900) from the top left of the master, counting from zero. It reproduces the original RGB16 samples exactly. The detail has 53 pixels missing at least one band.

The three ACS images and their three weight maps have stale internal FITS checksum metadata with DATASUM recorded as zero. Each matched the archive MD5 and three independently retrieved byte ranges. Retain all six original files unchanged.

## Framing and colour

The recipe verifies the rectified TAN grids, then rotates and crops with bilinear sampling at the original scale of 0.06000 arcsec per pixel. The angle from the output x-axis to its representation in the vertically flipped FITS array is 51.292° clockwise. Processing records contain the exact affine transforms. The comparison follows the identical crop and rotation on the published RELICS grid. Only Hubble science samples contribute to the rendering.

The rendering uses inverse sensitivity and pivot wavelength for relative colour scaling, then subtracts a robust background. F435W and F606W supply most of the blue. F606W, F814W and F105W supply green. F814W and the four infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement retain structure in the brighter galaxies.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F435W | 100.000% | 31 | 31 |
| F606W | 100.000% | 8 | 8 |
| F814W | 100.000% | 0 | 0 |
| F105W | 99.938% | 5,646 | 0 |
| F125W | 99.948% | 4,754 | 0 |
| F140W | 99.938% | 5,625 | 0 |
| F160W | 99.948% | 4,699 | 0 |

Support requires finite measurements and finite positive weight across the interpolation footprint. The recipe tests for isolated spikes against neighbouring bands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 6,758 positions with incomplete coverage and omits the display enhancements. Every output pixel has at least 3 measured filters. At incomplete positions only, the display borrows the nearest available band in wavelength order, scaled to local colour. Small offsets between epochs, stellar spikes and isolated residual hits can remain. This visual rendering is unsuitable for photometry.

## Credits and comparison

NASA/ESA HST, ACS/WFC, WFC3/IR and the RELICS team. Data from the Mikulski Archive for Space Telescopes at STScI. [RELICS comparison](https://archive.stsci.edu/hlsps/relics/abell2163/color_images/hlsp_relics_hst_acs-wfc3ir_abell2163_multi_v1_color.png) by NASA, ESA and the RELICS team, STScI.

## Reproduction

Restore the 7 science mosaics, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. The comparison file official.jpg was converted from the linked PNG via OpenCV at JPEG quality 98. Restore the corresponding 7 weight maps, inputs-sha256.json and provenance.json under hubble/src-images/supplement. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_517_525_530.py 517 --render --export

## Licence of this image

This image uses [RELICS](https://archive.stsci.edu/hlsp/relics) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; RELICS team (doi:10.17909/T9SP45); MAST/STScI, CC BY 4.0. Processing: Mind Margins.
