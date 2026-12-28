# NGC 520 · DS-391

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-520-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.64.0/ngc-520-hubble-layers.zip) (55 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

The 3,215 × 1,804 px RGB16 image shows the dust lane and star-forming regions of the interacting galaxies. The view uses 0.05 arcsec per pixel, north 145° left of vertical. Trimming 44 px on the left, 12 px on the right and 24 px at bottom removes the defective edge and unsupported corner of the comparison field.

## Measurements

NASA/ESA Hubble programme 9735, PI Brad Whitmore, observed N520-POSITION-4 on 22 October 2004. Three ACS/WFC single-visit products from visit 11 supply blue (F435W, 2,400 s), green (F555W, 1,000 s) and red (F814W, 1,200 s). The archive products were verified on 28 December 2026. Each filter uses its own WCS and exposure weights. The F435W and F814W checks found 900 and 699 consistent features respectively against F555W, each with a median separation below 0.30 px. The original WCS registration was retained.

## Display and controls

The three bands use independent low-percentile sky estimates and smoothed 99th-percentile scales. An asinh stretch brings out the extended light around the merger. Chrominance smoothing reduces colour noise while local luminance enhancement preserves detail in the central dust lane. The display gives the dust filaments slightly darker tones than the published view. Some isolated colour specks remain.

The measured-only control leaves all 302 positions lacking reliable three-band support black. In the display master, small dropouts use a normalized 2.1 px Gaussian average from the same filter. One-band outliers use a local median, with a second masked local average to reduce remaining isolated spikes. White masks identify each filter's unsupported and outlier positions. The three 16-bit grayscale layers show each aligned filter before these corrections. See hubble/out/inputs.json for the source identifiers and checksums, levels.json for the stretches and registration.json for the candidate fits.

The [ESA/Hubble reference](https://esahubble.org/images/heic0810aq/) is credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and B. Whitmore (STScI). It is used only for comparison.

Restore the three drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_353_369_391.py 391 --stage --force --prepare --level --render --export
