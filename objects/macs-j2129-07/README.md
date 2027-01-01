# DS-477 · MACS J2129−07

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j2129-07-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.93.0/macs-j2129-07-hubble-layers.zip) (47 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Includes a [1,000 × 800 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

This six-filter view of MACS J2129.4−0741 in the southern sky uses [CLASH](https://archive.stsci.edu/prepds/clash/) version 1 Hubble mosaics from ACS/WFC and WFC3/IR. The main rendering measures **1,840 × 1,970 px**. The **1,000 × 800 px** detail starts at pixel (430, 595) from the top left of the master, counting from zero. It reproduces the original RGB16 samples exactly.

## Framing and colour

All six selected science images and their weight maps use a shared 5,000 × 5,000 TAN grid at 0.065 arcsec per pixel. The recipe checks the linear sky coordinates and ignores residual detector SIP keywords on the rectified products. It reverses row order and trims from (1570, 1505) on the north-up grid. East points left. The native samples stay on their original grid.

The rendering uses each band's inverse sensitivity and pivot wavelength for relative colour scaling, then subtracts a robust background level. F435W, F606W and a small F814W contribution supply blue. F606W, F814W and F105W contribute green. F814W and the three infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement retain fine structure and reduce low-level colour noise. This visual rendering is unsuitable for photometry.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F435W | 98.221% | 64,496 | 266 |
| F606W | 99.935% | 2,341 | 90 |
| F814W | 99.969% | 1,141 | 8 |
| F105W | 99.160% | 30,456 | 0 |
| F125W | 99.011% | 35,833 | 4 |
| F160W | 99.235% | 27,724 | 0 |

Support requires finite data and finite positive weight. We flag sharp single-filter excursions inconsistent with the local median and nearby passbands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 102,149 positions with incomplete six-band coverage and omits the display enhancements. The detail contains 26,418 such positions. Every output pixel has at least 1 measured filters. At missing samples only, the display uses a locally scaled estimate from the nearest supported band on each available side in wavelength, weighted by inverse log-wavelength separation. Diffraction spikes, small outliers and colour fringes can remain.

## Credits and comparison

NASA/ESA HST, ACS/WFC, WFC3/IR and the CLASH team. Data from the Mikulski Archive for Space Telescopes at STScI. The [CDS/P/HST/color comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FHST%2Fcolor&width=2600&height=2600&projection=TAN&coordsys=icrs&ra=322.358583333&dec=-7.691333333&fov=0.051000000&format=jpg) is a survey rendering aligned to the science image. Its colour seams and streaks may reflect the survey processing. Comparison images provide no science samples. The separate [ESA/Hubble opo1726c view](https://esahubble.org/images/opo1726c/) shows a same cluster in a different orientation. We registered and rotated that reference by approximately 55.8° using common sources to compare the native detail. Credit NASA, ESA, Marc Postman (STScI) and the CLASH team.

## Reproduction

Restore the six DRZ mosaics, six matching WHT maps, inputs-sha256.json, prefetch-provenance.json, official.jpg, opo1726c.jpg and upper-reference.json under hubble/src-images. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_470_477_482.py 477 --render --export

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
