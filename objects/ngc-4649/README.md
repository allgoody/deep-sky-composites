# NGC 4649 (Messier 60) – Hubble nuclear field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4649-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.55.0/ngc-4649-hubble-layers.zip) (49 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

[NASA, ESA – Arp 116, heic1213a](https://esahubble.org/images/heic1213a/). The 2120 × 2120 portrait spans 106 arcsec at the ACS scale of 0.05 arcsec per pixel. The wider reference includes NGC 4647. The locator and matched crop show the selected M60 field. Reference pixels serve registration and comparison only.

## Observations

- ACS/WFC, programme 9401 visit 03, 17 June 2003. F475W for 750 seconds and F850LP for 1,210 seconds provide the principal blue and red measurements.
- WFPC2, programme 6286 visit 03, 28 April 1996. F555W for 2,100 seconds and F814W for 2,500 seconds cover most of the ACS detector gap. Effective resolution varies with the detector.
- WFC3/UVIS, programme 17756 visit 12, 10 April 2025. F390W for 900 seconds provides measured brightness where all four longer-wavelength observations have missing data.

The observations span 29 years. Stellar motions and variability can affect colour. The workflow reprojects weighted science signal and fits small corrections using phase correlations with the corresponding reference field. Median registration residuals for ACS, WFPC2 and WFC3 are approximately 0.13, 0.22 and 0.31 pixels.

## Coverage and colour

The registered, stretched F555W and F814W layers blend into the respective ACS colours, rising from an 8.5% contribution in overlapping interiors to full weight at the ACS gap. Green combines the blue and red sides. Nonlinear highlights retain the concentration towards the nucleus.

Of 4,494,400 pixels, 761 lack one or both optical colours. The display estimates those colours from nearby paired measurements. All 420 pixels unsupported in the four optical bands have F390W coverage. The recipe matches the blue exposure to neighbouring optical brightness and smooths that signal over 2.4 pixels. A short transition affects 11,036 positions including the weak areas. Subtle changes in noise or resolution may remain.

The masks identify each filter's omissions, colour estimates, F390W-only positions and transition. The measured-only control shows the four longer-wavelength layers without that correction. All five display layers retain their own coverage. This composite does not support photometry.

## Reproduction

From the workshop root, place the calibrated ACS data and reference JPEG under `objects/ngc-4649/hubble/src-images/`, WFPC2 files in its `supplement/` directory and the WFC3 file under `blue/`. Run `python -I tools/combine_ngc4649_laptop.py --reproject --control` and then `python -I tools/combine_ngc4649_laptop.py --export`.

