# DS-530 · MACS J0417.5−1154

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j0417-5-1154-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.95.0/macs-j0417-5-1154-hubble-layers.zip) (64 MB). 7 grayscale layers, 16 masks, measured-only control, source checksums and processing notes. Includes a [1,280 × 920 px native detail](auxiliary/hubble-7-filters-detail.png).

The optical images combine programme 14096 in F435W with 12009 in F606W and F814W. WFC3/UVIS supplied F606W. Programme 14096 supplies the infrared mosaics. The RGB16 master measures **2,010 × 2,294 px**. The **1,280 × 920 px** detail starts at pixel (75, 760) from the top left of the master, counting from zero. It reproduces the original RGB16 samples exactly. The detail has 201 pixels missing at least one band.

A narrow streak runs down and to the left from the upper edge in the F435W and F814W mosaics. For display only, the recipe estimates its additive cross-section at 100-pixel intervals, excluding sources detected in F606W or F160W from the fit. It subtracts a positive model relative to the background on either side and tapers the ends. White pixels in the two streak masks mark the affected regions. The processing record contains the profiles. The grayscale layers and the measured-only control retain the streak. The correction covers 10,749 F435W pixels and 22,809 F814W pixels. Faint residuals, the large star’s diffraction spikes on the right, and fine diagonal traces in the lower left remain.

## Framing and colour

The recipe verifies the rectified TAN grids, then rotates and crops with bilinear sampling at the original scale of 0.06000 arcsec per pixel. The angle from the output x-axis to its representation in the vertically flipped FITS array is -17.316° clockwise. Processing records contain the exact affine transforms. The comparison follows the identical crop and rotation on the published RELICS grid. Only Hubble science samples contribute to the rendering.

The rendering uses inverse sensitivity and pivot wavelength for relative colour scaling, then subtracts a robust background. F435W and F606W supply most of the blue. F606W, F814W and F105W supply green. F814W and the four infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement retain structure in the brighter galaxies.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F435W | 100.000% | 4 | 4 |
| F606W | 100.000% | 0 | 0 |
| F814W | 100.000% | 20 | 20 |
| F105W | 99.852% | 6,808 | 0 |
| F125W | 99.883% | 5,396 | 0 |
| F140W | 99.847% | 7,049 | 0 |
| F160W | 99.854% | 6,723 | 0 |

Support requires finite measurements and finite positive weight across the interpolation footprint. The recipe tests for isolated spikes against neighbouring bands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 9,553 positions with incomplete coverage and omits the display enhancements. Every output pixel has at least 3 measured filters. At incomplete positions only, the display borrows the nearest available band in wavelength order, scaled to local colour. Small offsets between epochs, stellar spikes and isolated residual hits can remain. This visual rendering is unsuitable for photometry.

## Credits and comparison

NASA/ESA HST, ACS/WFC, WFC3/UVIS, WFC3/IR and the RELICS team. Data from the Mikulski Archive for Space Telescopes at STScI. [RELICS comparison](https://archive.stsci.edu/hlsps/relics/macs0417m11/color_images/hlsp_relics_hst_acs-wfc3ir_macs0417m11_multi_v1_color.png) by NASA, ESA and the RELICS team, STScI.

## Reproduction

Restore the 7 science mosaics, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. The comparison file official.jpg was converted from the linked PNG via OpenCV at JPEG quality 98. Restore the corresponding 7 weight maps, inputs-sha256.json and provenance.json under hubble/src-images/supplement. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_517_525_530.py 530 --render --export

## Licence of this image

This image uses [RELICS](https://archive.stsci.edu/hlsp/relics) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; RELICS team (doi:10.17909/T9SP45); MAST/STScI, CC BY 4.0. Processing: Mind Margins.
