# DS-470 · MACS J1931−26

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j1931-26-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.93.0/macs-j1931-26-hubble-layers.zip) (37 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Includes a [960 × 760 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

This six-filter view of MACS J1931.8−2635 uses [CLASH](https://archive.stsci.edu/prepds/clash/) version 1 Hubble mosaics from ACS/WFC and WFC3/IR. The main rendering measures **1,720 × 1,600 px**. The **960 × 760 px** detail starts at pixel (460, 420) from the top left of the master, counting from zero. It reproduces the original RGB16 samples exactly.

## Framing and colour

All six selected science images and their weight maps use a shared 5,000 × 5,000 TAN grid at 0.065 arcsec per pixel. The recipe checks the linear sky coordinates and ignores residual detector SIP keywords on the rectified products. It reverses row order and trims from (1560, 1700) on the north-up grid. East points left. The native samples stay on their original grid.

The rendering uses each band's inverse sensitivity and pivot wavelength for relative colour scaling, then subtracts a robust background level. F435W, F606W and a small F814W contribution supply blue. F606W, F814W and F105W contribute green. F814W and the three infrared bands contribute red. Signal-dependent smoothing, a nonlinear stretch and local contrast enhancement retain fine structure and reduce low-level colour noise. This visual rendering is unsuitable for photometry.

## Coverage

| Filter | Supported | Unsupported pixels | Including rejected spikes |
| --- | ---: | ---: | ---: |
| F435W | 98.421% | 43,466 | 352 |
| F606W | 98.492% | 41,501 | 408 |
| F814W | 99.931% | 1,903 | 35 |
| F105W | 97.916% | 57,362 | 0 |
| F125W | 95.294% | 129,497 | 1 |
| F160W | 97.925% | 57,099 | 8 |

Support requires finite data and finite positive weight. We flag sharp single-filter excursions inconsistent with the local median and nearby passbands. White in the unsupported masks identifies excluded measurements, including the white pixels in the outlier masks. Unsupported pixels are black in each stretched grayscale layer. The measured-only control excludes all 213,463 positions with incomplete six-band coverage and omits the display enhancements. The detail contains 39,046 such positions. Every output pixel has at least 2 measured filters. At missing samples only, the display uses a locally scaled estimate from the nearest supported band on each available side in wavelength, weighted by inverse log-wavelength separation. Diffraction spikes, small outliers and colour fringes can remain.

The optical chip gaps overlap at 1,248 pixels. Near the crossing we also reject anomalously high optical samples lacking any nearby infrared counterpart. Infrared measurements alone support the rendering at those locations. The local colour is approximate and faint residual detector structure may remain.

## Credits and comparison

NASA/ESA HST, ACS/WFC, WFC3/IR and the CLASH team. Data from the Mikulski Archive for Space Telescopes at STScI. The [CDS/P/HST/color comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS%2FP%2FHST%2Fcolor&width=2600&height=2600&projection=TAN&coordsys=icrs&ra=292.956750000&dec=-26.575805556&fov=0.051000000&format=jpg) is a survey rendering aligned to the science image. Its colour seams and streaks may reflect the survey processing. Comparison images provide no science samples.

## Reproduction

Restore the six DRZ mosaics, six matching WHT maps, inputs-sha256.json, prefetch-provenance.json, official.jpg and upper-reference.json under hubble/src-images. With the workshop environment active, run from its root

    python.exe -I tools/combine_week4_470_477_482.py 470 --render --export

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
