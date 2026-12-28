# NGC 1850

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1850-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/ngc-1850-hubble-layers.zip) (41 MB). 5 grayscale layers, 10 masks, measured-only control, source checksums and processing notes.

Hubble WFPC2 · 2,362 × 1,486 px · 16-bit RGB · 0.04554 arcsec per output pixel

The bright cluster and the smaller group at lower right share this field with an arc of glowing gas. The blue arc traces H-alpha. This is a representative-colour assignment, since that emission line is red in visible light.

## Data and processing

NASA/ESA Hubble WFPC2 observations via MAST at STScI. Programme 5559 supplied F439W, F569W and F791W on 3 April 1994. Programme 6101 supplied F656N and F675W on 5 February 1996. The display uses the Planetary Camera pixel scale. The Wide Field chips sample the sky more coarsely. [Comparison image heic0108a](https://esahubble.org/images/heic0108a/) by ESA, NASA and Martino Romaniello (European Southern Observatory).

We aligned the five drizzled images to F569W, using FITS coordinates and stellar matches. After background subtraction and independent percentile scaling, F439W and F569W provide blue, F569W and F675W green, and F791W, F675W and F569W red. A positive F656N excess over scaled F675W adds blue and cyan. The scaling is for display and does not measure a calibrated emission-line flux.

Chip layouts and pointings differ between visits. In the outer arc, F439W and F791W are absent over part of the frame. The display uses the available F569W and F675W continuum there. Small detector holes use neighbouring weighted samples. Areas with incomplete five-band coverage account for 456,978 of 3,509,932 positions. The control leaves those positions black. Bright stellar cores, narrow chip seams and residual detector streaks warrant caution.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_379_396_419.py 379 --stage --force --prepare --level --render --export
