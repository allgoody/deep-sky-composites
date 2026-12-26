# Abell 370 | DS-169

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [abell-370-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.47.0/abell-370-hubble-layers.zip) (70 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes an arc detail and an alternate retaining the foreground star trail.

Seven public HST Frontier Fields products from programme 14038, registered on F814W, cover a 2268 × 2664 pixel field at 0.05 arcsec per pixel. North points 27.9 degrees right of vertical. The crop excludes outer detector edges and a small unsupported area on the right in the infrared exposures. The paired reference is trimmed to match. The detail view shows the large arc below the cluster centre.

## Inputs

- ACS/WFC F435W, F606W and F814W from January 2016, approximately 5140 seconds each.
- WFC3/IR F140W from July 2015 and F105W, F125W and F160W from July to September 2016, approximately 5512 to 5612 seconds each.

The rendering uses one visit per filter and therefore has less depth than the full published mosaic. It combines epochs. The coarse infrared samples are resampled onto the finer optical grid. Centroids of common objects yield small corrections to the WCS. Across 203 to 316 matched features per band the median radial residual is 0.08 to 0.21 pixel. All seven coverage masks are white throughout the final field, denoting positive exposure weights.

## Colour and artefacts

F435W and F606W drive the blue channel. F606W, F814W and F105W contribute most to green. F814W and the four infrared bands colour the diffuse light gold. The processing applies relative sky offsets, an asinh stretch, signal-dependent smoothing, local brightness contrast and highlight compression. The layers use individual display scales. This is a visual interpretation and unsuitable for quantitative analysis.

The optical outlier masks mark same-band median replacements in white. Neighbouring filters and low detector weights identify candidate particle hits, particularly in the diagonal strip across F435W. Weak compact sources may be attenuated. Some specks and diffraction streaks remain.

A saturated foreground star near the lower edge produced a charge trail along a diffraction spike. The primary reduces that trail with nearby same-band samples on either side, with a small smoothing margin. The core stays saturated and the spike colour can change across the affected region. White in each optical star mask marks treated samples. The star-area mask includes filtering margins. The alternate unrepaired-star.png retains the trail and matches the primary exactly outside those 17,276 pixels. The star comparison shows the alternate at left and the corrected display at right.

The MAST product records and SHA-256 ledger identify all seven inputs. To rebuild with the source files and official.jpg restored, use the workshop Python -I and run hubble/out/combine_abell370.py with --prep --force --register --export.

[Published comparison, heic1711a](https://esahubble.org/images/heic1711a/). Credit NASA, ESA/Hubble, HST Frontier Fields. No comparison pixels were used in the composite.
