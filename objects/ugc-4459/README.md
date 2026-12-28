# UGC 4459 (DDO 53)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ugc-4459-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.77.0/ugc-4459-hubble-layers.zip) (76 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes.

The Hubble portrait covers 82 × 101 arcseconds at 0.03962 arcseconds per pixel. The native output is **2080 × 2544 px**, 16-bit RGB. Patches of young blue stars cross an older stellar field. The rose-coloured arcs trace narrowband emission around bright stellar associations.

## Science and comparison

- NASA/ESA Hubble, WFC3/UVIS GO 13364 visit 61 (D. Calzetti), F275W, F336W and F438W.
- NASA/ESA Hubble, ACS/WFC GO 10605 visit 05 (E. Skillman), F555W and F814W, 4768 s each.
- NASA/ESA Hubble, WFC3/UVIS GO 16316 visit A9 (E. Sabbi), F657N, 720 s.
- The [Sloan Digital Sky Survey DR18](https://www.sdss.org/collaboration/credits/) [optical comparison](https://skyserver.sdss.org/dr18/SkyServerWS/ImgCutout/getjpeg?ra=128.5292566667&dec=66.17873611111&scale=0.3&width=800&height=800) was registered using 78 compact sources. The ground-based image has coarser resolution and a different passband mix. The paired view uses a matching crop.

## Processing

Drizzled MAST products were projected using their celestial WCS and aligned to the F555W image using compact sources. Across the other five filters the median positional residuals are 0.12–0.40 pixel. The display scales the sky-subtracted channels by their smoothed 99th percentiles. Blue combines ultraviolet and optical light, green mostly F555W and red mostly F814W. A smoothed F657N signal after partial continuum subtraction boosts pink emission. This is a relative colour rendering, unsuitable for line photometry.

The 54 positions without complete filter support use local same-band averages in the display. Individual anomalous peaks are attenuated using cross-filter checks and local filtering. The shallow F657N exposures show particularly strong cosmic rays in low-coverage strips. The F657N mask marks 69,074 positions (1.31%) including a margin around suspect peaks, where the display uses a weighted neighbourhood estimate. Weak residuals or suppressed compact emission are possible. The three supplementary inputs and their provenance belong under hubble/src-images/supplement/.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_377_414.py 414 --stage --force --prepare --level --render --export
