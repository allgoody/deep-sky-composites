# Phantom Streak Nebula (NGC 6741)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [phantom-streak-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.87.0/phantom-streak-hubble-layers.zip) (2 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

NASA/ESA Hubble WFPC2 · 518 × 518 px · 16-bit RGB · 0.04554 arcsec per pixel

A bright inner shell encloses the central star. Fainter red emission extends beyond both ends of the shell.

## Observation and colour

Hubble Advanced Products from MAST at STScI, programme 7501, visit 04, 1998-04-21. The drizzled exposures are F502N (600 s), F555W (120 s), F658N (600 s). [Comparison potw1022a](https://esahubble.org/images/potw1022a/) by ESA/Hubble and NASA.

The reconstruction uses the Planetary Camera sampling and projects the science planes with their drizzle weights onto one grid. F502N supplies blue, broad F555W supplies green and F658N supplies red. A gentle lift in faint [N II] and a colour balance for V-bright stars improve the visibility of the wings and the stellar field. Eight common compact sources per comparison placed the F555W and F658N images approximately 14 pixels left and 3 pixels below F502N. We corrected these residual offsets and separately aligned the reference using field stars.

## Coverage and checks

6,985 of 268,324 output pixels (2.60%) lack at least one band. 0 lack all three. No unsupported position lies more than 5 pixels from a measurement in its own filter. The display estimates small holes from nearby valid values of that band, reduces faint noise, adjusts local contrast and replaces 2 isolated outlier samples. White pixels in each unsupported and outlier mask identify the respective locations.

The measured-only control applies the colour mapping before cosmetic corrections and blacks out any position lacking complete coverage. The three grayscale layers are individually stretched, aligned 16-bit display planes. These files are intended for visual interpretation. The ESA/Hubble JPEG supplies only the comparison.

## Reproduction

The workshop's hubble/out folder records the product identifiers and hashes in inputs.json, the sky and display levels in levels.json, registration diagnostics in registration.json and measured image sizes in image-dimensions.csv. Restore the products, prefetch-provenance.json and official.jpg under hubble/src-images. Run from the workshop root

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week4_428_441_458.py 428 --stage --force --render --export
