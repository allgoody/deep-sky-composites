# Messier 92

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [messier-92-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/messier-92-webb-layers.zip) (42 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This 1,760 × 1,936 px RGB16 detail shows a dense stellar field in Messier 92, sampled at the 0.0312 arcsec scale of the short-wavelength mosaic. The detector gap across the cluster centre is visible in the wider context. The comparison is a registered crop of [Webb release m92a](https://esawebb.org/images/m92a/), credited to NASA, ESA, CSA, A. Pagan (STScI). Its pixels serve only as a visual reference.

## Observations and processing

All four calibrated NIRCam mosaics come from JWST programme 1334, observation 001, target 001, 20 June 2022. MAST provided the Stage 3 i2d science images and weight maps. F090W contributes blue, F150W cyan, F277W yellow and F444W red. The longer-wavelength bands have coarser native sampling. Registration uses the WCS and residual stellar offsets below half a short-channel pixel. Nonlinear per-band compression, smooth colour weighting and a shared brightness stretch retain the measured diffraction patterns. The colour presentation is illustrative.

## Support and control

Where channels are missing, the available ones supply the display signal. White in each filter mask marks positive-weight support. Across 3,407,360 samples, F090W lacks 472, F150W lacks 475, F277W lacks 1,410 and F444W lacks 609. The four stretched layers preserve those holes as black.

At 227 positions (0.00666%) all four bands lack support. These holes are inside bright stellar cores. The mosaics have no pixel-level DQ extensions to confirm the cause. The primary uses a local Gaussian-weighted mean of surrounding measured brightness in neutral colour at these positions only. The display-core mask marks every estimate in white. The measured-only control leaves these positions black. The estimates recover no stellar structure and cannot measure flux. Bright stars may still have colour fringes from diffraction, sampling differences or partial band support.

The 2,473 × 1,099 px wider context samples the mosaics at a quarter of the primary linear resolution. It retains the central gap, shorter detector gaps and empty edges. The support map encodes the number of contributing bands from zero (black) to four (white) on that grid. The main portrait uses a region inside a single short-wavelength chip.

Reproduce with `tools/combine_messier92_laptop.py --stage --force --render --export` from the workshop root.
