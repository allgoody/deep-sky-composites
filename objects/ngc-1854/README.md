# NGC 1854 · Hubble ACS/WFC

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1854-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.39.0/ngc-1854-hubble-layers.zip) (18 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source URLs and SHA-256 checksums. Repair maps identify altered samples.

A two-band view of the cluster and field stars in the Large Magellanic Cloud at 2,922 × 1,822 pixels. The field spans about 146 × 91 arcseconds. The pale blue and peach stars show relative differences between two broadband measurements.

## Inputs and comparison

[MAST](https://mast.stsci.edu/) HAP-SVM combined DRC images from programme 9891, visit 56, acquired 7 October 2003. The two measured filters are F555W, 50 seconds, and F814W, 40 seconds. Product identifiers, sizes, URLs and input SHA-256 digests are recorded in the provenance file.

[Published comparison, potw1625a](https://esahubble.org/images/potw1625a/). Credit ESA/Hubble & NASA. Its field-star positions guided framing. All image signal comes from the calibrated archive files.

## Processing

Run hubble/out/combine_clusters.py with the workshop Python using -I and the --export flag. Inputs are hash checked. Science images are sampled with their weights on one common sky grid near the native 0.05 arcsec per pixel scale. A shared framing correction aligns the stars to the comparison. The field has positive weight across both filters. Across 1,191 matched peaks the median inter-band separation is 0.039 pixel.

A thin streak crosses the cluster in each band. Its centre shifts by about 2.1 pixels between filters while the stars agree, consistent with a detector artifact. Each streak was fitted independently with a curved centre line and a Gaussian cross-section, using robust residuals against the surrounding background. The fits have sigma near 0.59 pixel. Only the fitted additive signal was subtracted. The trail-check image shows native-scale sections before and after this correction.

Isolated strong excursions without support in the second filter were rejected and replaced with local weighted samples. The repair masks mark the fitted streak and outlier corrections in white, about 0.85% of F555W and 0.71% of F814W. Some fine detector residuals may remain. Very blue or red sources and saturated cores can have uncertain colours.

Each layer uses noise suppression and an inverse hyperbolic sine stretch with a soft rolloff. The composite uses F555W for the blue contribution, F814W for red and a weighted blend for green, with smoothed colour differences. No sharpening or enlargement. The native image is smaller than a 4K frame.
