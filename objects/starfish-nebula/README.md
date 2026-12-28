# Starfish Nebula (Hen 2-47)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [starfish-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.76.0/starfish-nebula-hubble-layers.zip) (3 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes.

Hubble WFPC2 · 584 × 584 px · 16-bit RGB · 0.04554 arcsec per output pixel

Several lobes surround the bright inner ring and central star of this compact planetary nebula. The image covers 26.6 arcseconds at the Planetary Camera sampling.

## Observations and processing

NASA/ESA Hubble WFPC2 images from MAST at STScI, programme 11090, visit 02, 7 February 2007. The three narrow bands F502N, F656N and F658N each have 1,600 s of exposure. F439W adds 200 s, F555W and F675W each add 120 s. [Comparison opo0733b](https://esahubble.org/images/opo0733b/) by NASA, ESA and the Hubble Heritage Team (STScI/AURA).

We projected the six drizzled measurements onto a common grid. Eight compact stars outside the nebula placed F502N 36 pixels left and 15 pixels above F656N after the header projection. We corrected that translation and checked the central star. The other bands aligned to the nearest pixel without a shift. A separate fit to eight field sources aligned the comparison.

The colour mapping uses F502N in blue, F656N in green and F658N in red, with channel blending and a smaller contribution from the broad bands. The strength of F656N also brightens the inner rim. We cropped the detector edges and kept the native sampling. About 1.97% of the field lacks a reliable measurement in at least one band, mostly F675W. The display uses nearby samples from each affected filter to estimate those gaps. The masks also identify seven outlier pixels in F439W.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_372_405_420.py 372 --stage --force --prepare --level --render --export
