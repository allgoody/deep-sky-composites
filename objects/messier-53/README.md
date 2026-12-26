# Messier 53 · NGC 5024

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-53-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.44.0/messier-53-hubble-layers.zip) (145 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes the unrepaired view and masks for short-exposure and estimated changes over 0.497% of the field. The ZIP includes a close-up.

The crowded cluster centre is surrounded by widely separated blue and orange stars. Hubble ACS/WFC programme 10775, visit 50 obtained both bands on 2 March 2006. The calibrated [MAST](https://mast.stsci.edu/) drizzled images each integrate 1,745 seconds. The [published reference](https://esahubble.org/images/potw1140a/) is credited to ESA/Hubble & NASA. Its pixels were used only for checking the view.

The master spans 3996 × 4116 pixels, with north 102.5° left of vertical. The adopted scale is 0.05 arcsec per pixel. The projection trims 66 samples from each side of the planned 4128 × 4248 field to avoid unsupported corners. Every pixel has measurements in both bands. F606W drives blue, F814W drives red, and their blend supplies green. Inverse hyperbolic sine stretches, colour separation and highlight compression bring out the individual stars. The greyscale layers are 16-bit display stretches.

## Bright star corrections

Several stellar cores have bled along detector columns. Two 45 s calibrated FLC exposures, one in each filter, provided less saturated measurements of these same stars. Both exposures also entered their respective drizzled products. After applying detector distortion corrections we fitted affine registrations using 382 local field patches per filter. Median residuals were 0.042 pixel for F606W and 0.048 for F814W.

The short images were used only where their lower count rates contradicted bright trails in the drizzled images. White in the short masks identifies substitutions from lightly smoothed short-exposure data. The estimate masks mark samples inferred from nearby valid short-exposure measurements where a quality flag prevented direct use. F606W has 53,715 direct and 20,179 estimated substitutions. F814W has 45,108 direct and 17,099 estimated substitutions. The masks cover a combined 81,745 pixels or 0.497% of the field. The unrepaired-stars alternate retains the original defects and is identical outside the masks. The before/after comparison of the brightest star shows the remaining diffraction spikes. Some coloured specks and residual streaks remain where stars saturated or lacked short-exposure coverage. Use the FITS inputs for quantitative work.

Reproduce with the workshop Python in isolated mode by running combine_messier53.py in hubble/out with --prep --force --register --export. Restore the drizzled FITS files in src-images and the two FLCs under short using the corresponding ledgers.
