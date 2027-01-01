# DS-525 · CL J0152.7−1357

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cl-j0152-7-1357-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.95.0/cl-j0152-7-1357-hubble-layers.zip) (69 MB). 8 grayscale layers, 16 masks, measured-only control, source checksums and processing notes. Includes a [1,460 × 1,100 px native detail](auxiliary/hubble-8-filters-detail.png).

The four optical images combine programme 14096 in F435W, 9290 in F625W and F850LP, and 10493 in F775W. Programme 14096 supplies the infrared mosaics. The RGB16 master measures **1,990 × 2,352 px**. The **1,460 × 1,100 px** detail starts at pixel (478, 670) from the top left of the master, counting from zero. It reproduces the original RGB16 samples exactly. The detail has 8 pixels missing at least one band.

## Framing and colour

The recipe verifies the rectified TAN grids, then rotates and crops with bilinear sampling at the original scale of 0.06000 arcsec per pixel. The angle from the output x-axis to its representation in the vertically flipped FITS array is 2.121° clockwise. Processing records contain the exact affine transforms. The comparison follows the identical crop and rotation on the published RELICS grid. Only Hubble science samples contribute to the rendering.

The rendering uses inverse sensitivity and pivot wavelength for relative colour scaling, then subtracts a robust background. F435W and F625W supply most of the blue. F625W, F775W, F850LP and F105W supply green. F775W, F850LP and the four infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement retain structure in the brighter galaxies.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F435W | 100.000% | 2 | 2 |
| F625W | 100.000% | 0 | 0 |
| F775W | 100.000% | 0 | 0 |
| F850LP | 100.000% | 0 | 0 |
| F105W | 99.864% | 6,346 | 0 |
| F125W | 99.905% | 4,435 | 5 |
| F140W | 99.855% | 6,788 | 0 |
| F160W | 99.907% | 4,345 | 0 |

Support requires finite measurements and finite positive weight across the interpolation footprint. The recipe tests for isolated spikes against neighbouring bands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 8,980 positions with incomplete coverage and omits the display enhancements. Every output pixel has at least 4 measured filters. At incomplete positions only, the display borrows the nearest available band in wavelength order, scaled to local colour. Small offsets between epochs, stellar spikes and isolated residual hits can remain. This visual rendering is unsuitable for photometry.

## Credits and comparison

NASA/ESA HST, ACS/WFC, WFC3/IR and the RELICS team. Data from the Mikulski Archive for Space Telescopes at STScI. [RELICS comparison](https://archive.stsci.edu/hlsps/relics/cl0152m13/color_images/hlsp_relics_hst_acs-wfc3ir_cl0152m13_multi_v1_color.png) by NASA, ESA and the RELICS team, STScI.

## Reproduction

Restore the 8 science mosaics, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. The comparison file official.jpg was converted from the linked PNG via OpenCV at JPEG quality 98. Restore the corresponding 8 weight maps, inputs-sha256.json and provenance.json under hubble/src-images/supplement. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_517_525_530.py 525 --render --export

## Licence of this image

This image uses [RELICS](https://archive.stsci.edu/hlsp/relics) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; RELICS team (doi:10.17909/T9SP45); MAST/STScI, CC BY 4.0. Processing: Mind Margins.
