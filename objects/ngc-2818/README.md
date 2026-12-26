# NGC 2818 — the inner cavity and outer wings

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2818-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.39.0/ngc-2818-hubble-layers.zip) (6 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source URLs and SHA-256 checksums. The colour master uses three bands. F469N and F673N are separate display layers.

The three-colour image uses WFPC2 narrowband observations from Hubble programme 11956, visit 06. The [ESA/Hubble comparison ann0901a](https://esahubble.org/images/ann0901a/) is credited to NASA, ESA and the Hubble Heritage Team (STScI/AURA). It provided the framing and visual reference. The image data come from calibrated [MAST products](https://mast.stsci.edu/).

## Five registered layers

The three bands in the colour master were acquired on 27 November 2008. F502N ([O III], 2,000 seconds, observation 208161790) supplies blue and a share of green. F656N (Hα, 1,600 seconds, 208158898) supplies most of the green. F658N ([N II], 2,000 seconds, 208161780) supplies red. A small blend across channels and colour separation make the inner cavity and brighter ridges easier to distinguish.

Two further grayscale layers are available separately. F469N (He II, 2,000 seconds, 208161771) dates from 28 November. F673N ([S II], 2,000 seconds, 208158908) dates from 27 November. Neither contributes to the colour master. The helium signal is faint and noisier. All five are display stretches, with independent sky subtraction and nonlinear scaling. Their values cannot be used to calculate line ratios.

## Processing and limitations

The 1,284 × 726 image covers 128.4 × 72.6 arcseconds at 0.1 arcsecond per pixel, matching wide-field sampling. North lies 15.2 degrees left of vertical. The finer archive drizzle grid was resampled using four weight-normalized samples per output pixel. The colour channels and F673N gave median stellar peak offsets of zero pixels against F502N. A separate F469N registration correction accounts for a median displacement of −0.39, −1.02 pixels measured across 18 stars.

All five projections have full field support. Samples with relative weight below 0.18 received a local weighted average within the same band. This affected 6, 8 and 7 pixels respectively for the three colour inputs and 18 and 0 in the supplemental layers. No other filter supplied replacement signal. Adaptive smoothing limits background noise. Local contrast and highlight compression bring out the ridges. Slight chip boundaries, horizontal detector structure, noise in the faint wings and clipped stellar peaks may remain.

The private workshop uses tools/fetch_laptop_139_147.py and tools/combine_ngc2818_laptop.py with --reproject --export. The SHA-256 ledger and products.json record the exact MAST filenames and retrieval details.
