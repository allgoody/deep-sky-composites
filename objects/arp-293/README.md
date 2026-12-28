# Arp 293 · NGC 6285 and NGC 6286 · DS-397

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arp-293-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.66.0/arp-293-hubble-layers.zip) (9 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

The 1,064 × 840 px RGB16 image shows the pair in near-infrared light, north 146.1° left of vertical. The view uses the original Hubble Advanced Products mosaic sampling of 0.12825 arcsec per pixel. Five pixels are removed from each side of the comparison field to avoid unsupported edges.

## Measurements and colour

NASA/ESA Hubble WFC3/IR programme 15241, PI Kirsten Larson, observed NGC 6286 and its companion on 17 December 2017. Visit 10 supplies F110W (251.75 s), F130N (2,011.74 s) and F160W (251.75 s). The three calibrated drizzled mosaics were registered against F160W. Similarity fits to 131 and 96 common sources gave median residuals of 0.18 px in F110W and 0.26 px in F130N.

The shorter and longer wavelengths supply blue and red. Green blends 52% F130N, 28% F110W and 20% F160W. The display applies asinh and compressive curves, with cooler tones in the faint envelopes and warmer tones toward the cores. These hues express the near-infrared signals in visible colours. Small dropouts affecting 71 positions use a normalized same-filter local average. Six flagged F130N pixels use local median treatment. Faint colour variations and the bright stellar diffraction patterns remain uncertain.

The [potw1947a comparison image](https://esahubble.org/images/potw1947a/) is credited to ESA/Hubble & NASA, K. Larson et al. It is reduced to the science image sampling for comparison.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_374_397_416.py 397 --stage --force --prepare --level --render --export
