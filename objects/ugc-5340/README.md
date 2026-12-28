# UGC 5340 (DDO 68)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ugc-5340-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.75.0/ugc-5340-hubble-layers.zip) (63 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

Hubble ACS/WFC · 3,810 × 1,710 px · 16-bit RGB · 0.05 arcsec per output pixel

The broad spread of resolved blue stars contrasts with compact pink clouds along the edges of this irregular galaxy.

## Observations and processing

NASA/ESA Hubble ACS/WFC observations from MAST at STScI, programme 11578 (A. Aloisi). Visit 01 supplied F814W on 27 April 2010. Visits 02 and 03 supplied F606W and F658N on 2 May. The broad bands each total 7,644 s and F658N totals 2,388 s. [Comparison image heic1421a](https://esahubble.org/images/heic1421a/) by NASA and ESA, with acknowledgement to A. Aloisi (STScI).

We projected all three drizzled measurements onto a common grid, checked the registration against F814W and removed the low-weight detector margins. Every retained pixel has support in all three bands. We used 952 compact matches to align the comparison.

F606W supplies the blue continuum and F814W the red continuum. Green blends these two filters. A smoothed excess in F658N over both scaled broad bands adds a pink tint to line-emitting regions. The calculation is for display and does not provide calibrated H-alpha fluxes. The display suppresses isolated single-band outliers and enhances local contrast before compressing bright highlights.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_383_390.py 383 --stage --force --prepare --level --render --export
