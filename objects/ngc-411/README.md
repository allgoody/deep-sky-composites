# NGC 411 · Hubble WFC3/UVIS

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-411-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.39.0/ngc-411-hubble-layers.zip) (25 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source URLs and SHA-256 checksums. Repair maps identify altered samples.

The cluster in the Small Magellanic Cloud is framed with its outer stars and the surrounding field. The master measures 3,668 × 2,752 pixels, about 145 × 109 arcseconds. The stellar colours are a display mapping of three measured bands.

## Data

Hubble programme 12257, visit 12, 28 August 2011. [MAST](https://mast.stsci.edu/) HAP-SVM combined DRC images with science and weight extensions. The input ledger records SHA-256 digests. The provenance file supplies exact product URLs, sizes and observation IDs.

| Filter | Exposure | Assigned colour |
|---|---:|---|
| F336W | 2,200 s | Blue |
| F475W | 1,520 s | Green |
| F814W | 1,980 s | Red |

[Published comparison, potw1303a](https://esahubble.org/images/potw1303a/). Credit ESA/Hubble & NASA. Its framing was checked with field-star positions. All composite flux comes from the calibrated archive files.

## Processing and checks

Run hubble/out/combine_clusters.py with the workshop Python using -I and the --export flag. Each input is verified and projected onto the same sky grid near the native scale, with bilinear sampling normalized by weight. A common rotation and offset align the crop to the comparison. Two rightmost columns with incomplete coverage were omitted. The final field has positive weight across all three bands.

Against F475W, 2,374 matched F336W stars and 1,870 matched F814W stars give median centroid separations of 0.060 and 0.035 pixel respectively. No further differential shift was applied.

Lower exposure along the detector join leaves single-band outliers. The reduction tests for supporting light in the other bands, suppresses isolated excursions using local valid samples, and limits anomalous positive values in weakly exposed areas. The three repair masks show these changes in white, covering approximately 1.74%, 0.11% and 0.08% of the field in filter order. A very blue source or a saturated star may therefore have an uncertain displayed colour. Some isolated detector artifacts may survive.

The reduction suppresses low-signal noise, stretches each band with an inverse hyperbolic sine transfer and soft highlight rolloff, then mixes the bands for luminance and smooths colour differences. The separate 16-bit layers preserve the individual display stretches. No sharpening or enlargement. The master is slightly narrower than a 4K screen and is best reviewed at native resolution.
