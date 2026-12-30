# DS-564 · SNR 0453−68.5

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [snr-0453-68-5-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.106.0/snr-0453-68-5-chandra-layers.zip) (3 MB). 5 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. The control, exposure, layers and support mask cover the wider field. Includes a [760 × 760 px wider view](auxiliary/chandra-wide.png).

The **326 × 326 px** RGB16 master `chandra-5-bands.png` frames the remnant at 0.492 arcsec per pixel. The **760 × 760 px** companion `chandra-wide.png` preserves the wider X-ray field at the same native sampling and shows a second energy palette. The master begins at (252, 182) in this wider field, counting from the upper left.

## Data and comparison

The source is NASA/CXC Chandra ACIS-S3 ObsID 1990, 2001-12-18, via NASA HEASARC. The [published comparison](https://chandra.harvard.edu/photo/2006/4snr/) by NASA/CXC/SAO is the lower-left image in the four-object release. The comparison follows the visible shell size in that panel. The master spans about 2.67 arcminutes and the companion about 6.23 arcminutes. Processing by Mind Margins. All render pixels derive from the event lists.

| Energy (eV) | Master events | Wide events |
|---|---:|---:|
| 360–570 | 12,739 | 13,965 |
| 570–730 | 21,010 | 22,063 |
| 730–970 | 21,123 | 22,272 |
| 970–1350 | 7,766 | 8,781 |
| 1350–4800 | 3,464 | 7,718 |

The lower edge of each energy interval is inclusive. Events are binned directly on the north-up tangent grid after chip good-time and energy checks. The geometric exposure uses the chip transform, occupied frame displacements, detector occupancy and the nominal live time of 38,641 seconds. Every point on the wider grid has at least 33,651 seconds of geometric support. The exposure and mask images cover this wider view. The measured-only control logarithmically displays grouped unsmoothed counts. The five individual layers are separately normalized smoothed rates.

## Display method

Gaussian scales of 2.52 and 4 pixels preserve relative shell structure according to local intensity. The energy fractions use 6.6 and 8.2 pixel smoothing. Softer photons appear red, intermediate bands green and harder emission blue, with the hard central knot emphasized by the highest band. The wider companion highlights the change from soft outer emission to hard emission in blue and includes nearby point sources. Colours and contrast are adaptive. The recipe uses geometric exposure only. Return to the calibrated event list for scientific analysis.

## Reproduction

Restore the source and input ledger under `chandra/src-images`, including `official.jpg` and its source JSON for comparison. From the project root run

    python.exe -I tools/combine_week4_564.py --prepare --export

The recipe uses `tools/week4_acis_geometry.py`. Add `--force` to rebuild cached detector geometry. The processing JSON records input hashes, observation metadata, crop coordinates and counts. The dimensions CSV records exported image sizes.
