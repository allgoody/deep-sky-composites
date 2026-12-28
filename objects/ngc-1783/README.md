# NGC 1783 · DS-369

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1783-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.64.0/ngc-1783-hubble-layers.zip) (92 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

The 3,907 × 2,279 px RGB16 image shows the star cluster in the Large Magellanic Cloud at 0.05 arcsec per pixel, with north 37.1° right of vertical. The frame uses the [ESA/Hubble comparison field](https://esahubble.org/images/potw1534a/) with 25 columns removed on the left, 34 rows at the top and two pixels on the other edges to limit weak detector coverage. The reference by ESA/Hubble & NASA, with acknowledgement to Judy Schmidt (geckzilla.com), is for comparison only.

## Measurements

NASA/ESA Hubble programme 10595, PI Paul Goudfrooij, observed ESO085-SC029 on 14 January 2006. Three ACS/WFC single-visit products from visit 07 supply blue (F435W, 770 s), green (F555W, 720 s) and red (F814W, 688 s). The archive files were verified on 28 December 2026. Each filter uses its own WCS and exposure weights. Matches against F555W gave median offsets under 0.04 px over 3,352 F435W and 3,360 F814W stellar centroids. No additional alignment was applied.

## Display and controls

Each band uses a low-percentile sky estimate, a smoothed 99th-percentile scale and an asinh stretch. Luminance enhancement keeps faint stars separate in the crowded centre. The brightest highlights approach white. Saturated cores, spikes and some detector artefacts remain. This is a display image with independent colour stretches.

The measured-only control leaves all 848 positions lacking reliable three-band support black. In the display master, small dropouts use a normalized 2.1 px Gaussian average from the same filter. One-band outliers use a local median, with a second masked local average to reduce remaining isolated spikes. White mask values identify each filter's unsupported and outlier positions. The three 16-bit grayscale layers show each aligned filter before these corrections. See hubble/out/inputs.json for the source identifiers and checksums, levels.json for the stretches and registration.json for the candidate fits.

Restore the three drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_353_369_391.py 369 --stage --force --prepare --level --render --export
