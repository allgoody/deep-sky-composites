# NGC 4569 (Messier 90)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4569-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.45.0/ngc-4569-hubble-layers.zip) (142 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up and separate records for the 2024 narrowband exposure.

The dark lane cutting across the nucleus and the scattered star-forming knots along the arms trace the inclined disc of this spiral. Compare the [ESA/Hubble release](https://esahubble.org/images/potw2442a/), credited to ESA/Hubble & NASA, D. Thilker, J. Lee and the PHANGS-HST Team. The published image served only as a visual reference.

## Observations

The six Hubble WFC3/UVIS mosaics from MAST cover two epochs. Programme 15654 visit 32 supplied F275W, F336W, F438W, F555W and F814W on 17 December 2019. Programme 17457 visit 12 added F657N on 1 December 2024. The latter records Hα, neighbouring nitrogen lines and continuum. The supplemental exposure has its own checksum and provenance record. Variable sources can change over these five years.

## Processing

The 4,010 × 3,790 frame is on a 0.03961 arcsecond grid with north 75.3° right of vertical. A small edge trim keeps coverage in all filters. Centroids of compact sources refine the initial world-coordinate registration. The narrowband image registered to F555W with a median residual of 0.37 pixel among 512 inliers. A faint diagonal trail in the lower F555W frame was reduced by subtracting its measured transverse profile in overlapping strips. A small residual can remain at high magnification.

F275W, F336W and F438W feed blue and cyan, F555W green and F814W red. A narrowband excess above a scaled optical continuum contributes pink and red. This is a display estimate of emission, unsuitable for line measurements. The stretch compresses the brightest core and preserves texture in the dust lanes. Smoothing is strongest in faint regions. A few residual coloured specks remain, particularly toward the corners and across the shallower detector join.

Each grayscale layer is a stretched 16-bit view. The six masks are white throughout because all retained pixels have positive exposure weights in all six filters. Exposure depth and noise still vary. The detail image is a direct crop of the upper-right arm at the original output sampling.
