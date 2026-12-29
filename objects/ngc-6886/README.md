# NGC 6886

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-6886-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.87.0/ngc-6886-hubble-layers.zip) (2 MB). 3 grayscale layers, 7 masks, measured-only control, source checksums and processing notes.

NASA/ESA Hubble WFPC2 · 526 × 526 px · 16-bit RGB · 0.04554 arcsec per pixel

Two lobes flank a bright inner shell. The central 24 arcseconds avoid the edges of the Planetary Camera.

## Observation and colour

Hubble Advanced Products from MAST at STScI, programme 11122, visit 15, 2008-03-22, 2008-03-23. The band totals are F502N (260 s), F656N (140 s), F658N (1200 s). [Comparison potw1102a](https://esahubble.org/images/potw1102a/) by ESA/Hubble & NASA.

The reconstruction preserves Planetary Camera sampling and projects the science planes onto one grid. The colour channels draw mainly on F502N for blue, F656N for green and F658N for red. The deep [N II] data also supply fine stellar detail. Three compact field sources placed F658N about nine pixels to the right and two above F502N after initial projection. We corrected that offset.

The combined HAP F656N product shows doubled stellar images. We retained it for diagnosis and rebuilt H-alpha from the same calibrated 100 s and 40 s Planetary Camera exposures, using only zero flags from the matching quality files. Count-rate disagreement allowed rejection of isolated positive events before exposure weighting. The F656N-rejected mask flags 1,033 output pixels touched by rejected samples. In both the control and the display the other exposure supplies the measurement where available. Cross-correlation with the F502N shell and checks on three stars supported a common offset of two pixels left and one up in the projected H-alpha pair. The detector mapping and rejection counts are in pc-registration.json.

## Coverage and checks

12 of 276,676 output pixels (0.004%) lack at least one band. 0 lack all three. No unsupported position lies more than one pixel from a measurement in its own filter. The display estimates those small holes from adjacent valid samples in the same band, reduces faint noise and adjusts local contrast. White pixels in each unsupported and outlier mask identify the respective locations.

The measured-only control applies the colour mapping before cosmetic corrections and blacks out any position lacking complete coverage. The three grayscale layers are individually stretched, aligned 16-bit display planes. These files are intended for visual interpretation. The ESA/Hubble JPEG supplies only the comparison.

## Reproduction

The workshop's hubble/out folder records the product identifiers and hashes in inputs.json, the sky and display levels in levels.json, registration diagnostics in registration.json and measured image sizes in image-dimensions.csv. Restore the four calibrated science and quality files and provenance.json inside hubble/src-images/supplement. Restore the HAP products, prefetch-provenance.json and official.jpg under hubble/src-images. Run from the workshop root

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week4_428_441_458.py 441 --stage --force --render --export
