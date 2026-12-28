# Hen 3-401

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hen-3-401-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.75.0/hen-3-401-hubble-layers.zip) (4 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

Hubble WFPC2 · 706 × 584 px · 16-bit RGB · 0.04554 arcsec per output pixel

Two faint lobes extend to either side of the bright central source. The field spans 32.15 × 26.60 arcseconds on the Planetary Camera grid.

## Observations and processing

NASA/ESA Hubble WFPC2 images from MAST at STScI, programme 6816, visit 01, 12 June 1997. F606W totals 2,400 s, F656N totals 400 s and F673N totals 1,200 s. [ESA comparison heic0209a](https://esahubble.org/images/heic0209a/) by the European Space Agency and Pedro García-Lario (ESA ISO Data Centre).

The drizzled measurements share a tangent plane based on the telescope coordinates. A fit to 56 compact sources matches the larger ESA display to this crop. We kept the native sampling and stretched the deep F606W image to recover the faint tips. F606W anchors the blue channel and the intensity in all three channels. F656N and F673N contribute colour, with a warmer tint where F656N is strong relative to F606W. Local contrast adjusts the colour balance of compact sources. These colours are illustrative.

The broad band has full coverage. The display estimates 10 low-weight F656N positions and 31 F673N positions from nearby supported samples in the same band. A median filter suppresses 45 F673N outlier-mask pixels. The masks and control retain the distinction between those cosmetic steps and the original measurements.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_383_390.py 390 --stage --force --prepare --level --render --export
