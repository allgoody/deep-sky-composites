# NGC 4459 · VCC 1154 · DS-374

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4459-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.66.0/ngc-4459-hubble-layers.zip) (1 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

The 432 × 370 px RGB16 detail shows the dust disc surrounding the nucleus of NGC 4459 in the Virgo Cluster. North is up. At 0.05 arcsec per pixel, the field spans 21.6 × 18.5 arcseconds, within the fully covered region on one side of the ACS detector gap.

## Measurements and colour

NASA/ESA Hubble ACS/WFC programme 9401, PI Patrick Côté, observed VCC 1154 on 17 July 2003. The two Hubble Advanced Products mosaics from visit 13 supply F475W (750 s, blue) and F850LP (1,210 s, red). Green is a 52% blue and 48% red mix. The independent sky offsets and asinh curves are display settings. Luminance enhancement reveals dust structure around the bright centre. Measurement peaks cannot be read from this stretch.

The pre-crop alignment check found a median displacement of 0.28 pixels across 55 compact features. Both filters retain their WCS alignment. All positions have measurements in both bands, and no outliers were replaced. The masks are empty and the control equals the master.

The [April 2010 Hubble Legacy Archive Image of the Month](https://hla.stsci.edu/iotm/hla_iotm-2010-04.html) shows the central field at twice the native sampling. The comparison retains the archive viewer's red crosshair and controls. The 864 × 740 px viewport is cropped from the published screenshot. Credit goes to the Hubble Legacy Archive, STScI, ST-ECF and CADC.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_374_397_416.py 374 --stage --force --prepare --level --render --export
