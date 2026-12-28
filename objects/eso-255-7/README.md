# ESO 255-7 (ESO 255-IG007)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [eso-255-7-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.76.0/eso-255-7-hubble-layers.zip) (46 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

Hubble ACS/WFC · 2,692 × 2,692 px · 16-bit RGB · 0.05 arcsec per output pixel

The bright centres of this interacting system sit along a luminous arc, crossed by irregular dust lanes. The frame spans about 2.24 arcminutes.

## Observations and processing

NASA/ESA Hubble ACS/WFC images from MAST at STScI, programme 10592 (Aaron Evans), visit 21, 19 April 2006. F435W contributes 1,350 s and F814W contributes 780 s. [Comparison heic0810cc](https://esahubble.org/images/heic0810cc/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).

We projected both drizzled exposures onto one grid and checked 203 matched compact sources. The median separation of about 0.32 pixels did not improve with a fitted transform, so the image retains the header registration. A separate fit to 340 sources aligns the comparison.

We estimated amplifier background levels from the outer sky and blended the corrections across the boundaries. F435W supplies blue and F814W supplies red. Green blends both bands. The stretch suppresses noise at low signal and protects bright cores. The overlapping exposures are shallower along the ACS detector gap. There, an additional check rejects sharp excursions that lack a counterpart in the other filter. The display replaces flagged samples using a local weighted average of measurements in the same band. That check can also reject genuine compact sources with extreme colour. F435W covers the entire image. Only 31 F814W positions fall below the support threshold.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_372_405_420.py 405 --stage --force --prepare --level --render --export
