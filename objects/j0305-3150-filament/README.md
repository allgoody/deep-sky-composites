# J0305−3150 filament field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [j0305-3150-filament-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.60.0/j0305-3150-filament-webb-layers.zip) (144 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

Webb NIRCam • 12 August 2022 • 4,516 × 4,043 px • three filters • false colour

## Inputs and comparison

Three calibrated mosaics from MAST, ASPIRE programme 2078, observation 007, target 009. F115W supplies blue, F200W green and F356W red, in the order shown in the [Webb ASPIRE reference](https://esawebb.org/images/aspire2/). Credit for the reference goes to NASA, ESA, CSA and F. Wang (University of Arizona). The reference crop removes the title and filter legend while retaining the compass. The composite includes no pixels from the reference.

The telescope’s target coordinates project near pixel (3065, 1731) measured from the top left. The quasar peaks at (3062, 1731) in each of the three mosaics before fine alignment. The detail in the review is a native-size crop centred there. This image shows the quasar’s field. Spectroscopy would be needed to distinguish the filament’s members from unrelated galaxies by redshift.

## Registration and rendering

Run `-I tools/combine_week2_aspire.py --stage --centroids --render --export` with the workshop interpreter after restoring the three files and official.jpg under webb/src-images.

The display uses the short-wave pixel scale, about 0.031 arcsecond per pixel. The long-wave band has coarser native sampling. Matching 92 sources in the comparison to F356W established the framing. All filters use the calibrated celestial WCS with bilinear interpolation weighted by valid coverage. Centroids of 140 F115W and 165 F200W sources gave residual median offsets from F356W of (+0.33, −0.045) and (+0.073, +0.143) pixel before correction.

We subtract a median sky level in each band and remove broad residual backgrounds in the short-wave images using a masked sky model at two scales. This reduces detector streaks and also attenuates extended low-brightness emission. An adaptive smoothing step favours the original measurements on bright sources. An inverse hyperbolic sine stretch, gradual highlight compression and less colour contrast in the faintest pixels keep distant objects visible. Some faint streaking and coloured specks persist near detector joins. Use the science files for quantitative work.

## Coverage

All pixels have at least one measured band. Of 18,258,188 positions, 18,123,073 have all three, 135,108 have two and seven have one. Missing channel counts are 72,397 in F115W, 62,481 in F200W and 244 in F356W. The display substitutes the mean of available stretched measurements for an absent channel. A single supported channel appears in greyscale. White in each mask marks an unavailable sample. Layers have zeros there, and measured-only.png blacks out the combined missing footprint (0.740%).
