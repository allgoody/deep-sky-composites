# Arp 269 — NGC 4485 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [arp-269-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.48.0/arp-269-hubble-layers.zip) (24 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The blue star-forming knots of NGC 4485 extend toward the right. The trail points toward its companion NGC 4490, which lies outside the frame to the lower right. This detail covers only part of the interacting pair.

## Observations

Two calibrated Hubble ACS/WFC mosaics from MAST, programme 10579 visit 07, each integrate 1,116 seconds on 19 November 2005. The archive target name is NGC4485-X1. The F435W and F606W filters match the [ESA/Hubble comparison](https://esahubble.org/images/potw1419a/), credited to ESA/Hubble & NASA with acknowledgement to Kathy van Pelt. The comparison image served only for visual checks.

## Field and colour

The 3,512 × 1,905 px master spans 175.6 × 95.25 arcseconds. North points 42.5° left of vertical. The grid uses the science images’ world coordinates at 0.05 arcsecond per pixel. A registration check against 850 compact sources found a median affine residual of 0.12 pixel. Removing 60 rows at the upper edge leaves positive exposure weight in both filters throughout.

F435W supplies blue and F606W supplies warm tones. Green blends the two readings. The stretch lifts the diffuse stellar light with an inverse hyperbolic sine curve and boosts small-scale contrast. Colours in the faintest parts are uncertain. The orange knots are broadband features and do not isolate an emission line.

The grayscale layers show each registered signal after sky subtraction and a display stretch. White in the masks marks local same-filter median replacements for likely particle hits and low-weight defects. Faint compact sources can be affected and some residual specks remain. Use the science arrays for measurements.

Restore the two FITS products and their ledgers under `objects/arp-269/hubble/src-images/` and run `python -I tools/combine_week2_259_261.py 259 --stage --force --render --export` from the workshop root.
