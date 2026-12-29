# NGC 6565

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-6565-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.87.0/ngc-6565-hubble-layers.zip) (3 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

NASA/ESA Hubble WFPC2 · 654 × 478 px · 16-bit RGB · 0.04554 arcsec per pixel

A bright oval shell encloses the central star. The deep [N II] exposure traces tenuous lobes outside the rim.

## Observation and colour

Hubble Advanced Products from MAST at STScI, programme 11122, visit 12, 2008-03-05. The band totals are F502N (320 s), F656N (160 s), F658N (1200 s). [Comparison potw1530a](https://esahubble.org/images/potw1530a/) by ESA/Hubble & NASA, with acknowledgement to M. Novak.

The reconstruction preserves Planetary Camera sampling and projects the science planes onto one grid. F502N supplies blue, F656N green and F658N red. Field stars gave median registration offsets below 0.3 pixel between band pairs, so we kept the header projection. The colour mapping emphasizes the faint shell and includes compact structure from the deep [N II] image in the luminance. We aligned the reference independently using 21 sources.

## Coverage and checks

All three filters cover the final crop. The F656N coadd contains only one exposure. Sharp positive peaks without comparable detail in either other band are probable cosmic rays. The display replaces 8,345 pixels (2.67%) in 152 small candidate regions including their margins, using nearby H-alpha measurements. The farthest replacement lies 5.84 pixels or less from an unmasked pixel. Real compact features can be affected, and residual hits may remain. The measured-only control retains these events. White pixels in each unsupported and outlier mask identify the respective locations.

The measured-only control applies the colour mapping before cosmetic corrections and blacks out any position lacking complete coverage. The three grayscale layers are individually stretched, aligned 16-bit display planes. These files are intended for visual interpretation. The ESA/Hubble JPEG supplies only the comparison.

## Reproduction

The workshop's hubble/out folder records the product identifiers and hashes in inputs.json, the sky and display levels in levels.json, registration diagnostics in registration.json and measured image sizes in image-dimensions.csv. Restore the products, prefetch-provenance.json and official.jpg under hubble/src-images. Run from the workshop root

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week4_428_441_458.py 458 --stage --force --render --export
