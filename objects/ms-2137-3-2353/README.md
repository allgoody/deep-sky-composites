# DS-482 · MS 2137.3−2353

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ms-2137-3-2353-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.93.0/ms-2137-3-2353-hubble-layers.zip) (40 MB). 7 grayscale layers, 15 masks, measured-only control, source checksums and processing notes. Includes a [960 × 820 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

This six-filter view of MS 2137.3−2353, also catalogued as MACS J2140.2−2339 uses [CLASH](https://archive.stsci.edu/prepds/clash/) version 1 Hubble mosaics from ACS/WFC and WFC3/IR. The main rendering measures **1,640 × 1,640 px**. The **960 × 820 px** detail starts at pixel (380, 440) from the top left of the master, counting from zero. It reproduces the original RGB16 samples exactly.

## Framing and colour

All six selected science images and their weight maps use a shared 5,000 × 5,000 TAN grid at 0.065 arcsec per pixel. The recipe checks the linear sky coordinates and ignores residual detector SIP keywords on the rectified products. It reverses row order and trims from (1640, 1640) on the north-up grid. East points left. The native samples stay on their original grid.

The rendering uses each band's inverse sensitivity and pivot wavelength for relative colour scaling, then subtracts a robust background level. F435W, F606W and a small F814W contribution supply blue. F606W, F814W and F105W contribute green. F814W and the three infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement retain fine structure and reduce low-level colour noise. This visual rendering is unsuitable for photometry.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F435W | 99.912% | 2,360 | 143 |
| F606W | 98.464% | 41,324 | 1,078 |
| F814W | 99.903% | 2,604 | 42 |
| F105W | 100.000% | 2 | 0 |
| F125W | 97.366% | 70,848 | 0 |
| F160W | 100.000% | 0 | 0 |

Support requires finite data and finite positive weight. We flag sharp single-filter excursions inconsistent with the local median and nearby passbands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 115,528 positions with incomplete six-band coverage and omits the display enhancements. The detail contains 42,146 such positions. Every output pixel has at least 2 measured filters. At missing samples only, the display uses a locally scaled estimate from the nearest supported band on each available side in wavelength, weighted by inverse log-wavelength separation. Diffraction spikes, small outliers and colour fringes can remain.

The F606W weight map leaves a rectangular gap across part of the central arc. A bright foreground star also leaves a charge trail in that passband. The F606W outlier mask includes 1,023 charge-trail samples identified along the streak by comparison with other ACS bands. An additional CLASH F625W science image and weight map supply a guide only where F606W is excluded. It provides 41,291 display samples, 39,374 in the detail, scaled using adjacent measured F606W and F625W light. The F625W-used mask shows those substitutions in white. The guide has a separate layer and masks and does not change primary coverage or the measured-only control. The saturated star core and diffraction spikes remain unsuitable for brightness measurements. Restore both supplemental FITS images, inputs-sha256.json and provenance.json under hubble/src-images/supplement for reproduction.

## Credits and comparison

NASA/ESA HST, ACS/WFC, WFC3/IR and the CLASH team. Data from the Mikulski Archive for Space Telescopes at STScI. The [CDS/P/HST/color comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FHST%2Fcolor&width=2600&height=2600&projection=TAN&coordsys=icrs&ra=325.063208333&dec=-23.661166667&fov=0.051000000&format=jpg) is a survey rendering aligned to the science image. Its colour seams and streaks may reflect the survey processing. Comparison images provide no science samples.

## Reproduction

Restore the six DRZ mosaics, six matching WHT maps, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_470_477_482.py 482 --render --export

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
