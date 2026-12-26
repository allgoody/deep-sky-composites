# SDSSCGB 10189

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [sdsscgb-10189-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.30.0/sdsscgb-10189-hubble-layers.zip) (18 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble ACS/WFC and WFC3/UVIS · 3586 × 2362 pixels · 142 × 94 arcsec

The galaxies near the centre-right show dust lanes, curved arms and clusters of pink knots. The ultraviolet signal is strongest in the compact region between the nuclei. The display colours highlight structure and do not give intrinsic stellar colours.

## Sources

NASA/ESA HST programme 16845, PI M. Sun, archive target SBS1520+503. See `hubble/src-images/week1-sha256.json` for hashes.

| Product | Date | Exposure | Role |
|---|---|---:|---|
| hst_16845_02_wfc3_uvis_f275w_iera02_drc.fits | 13 December 2021 | 2664 s | Ultraviolet emphasis |
| hst_16845_01_acs_wfc_f475w_jera01_drc.fits | 15 February 2022 | 1432 s | Blue optical |
| hst_16845_01_acs_wfc_f814w_jera01_drc.fits | 15 February 2022 | 740 s | Red optical |

[Comparison potw2307a](https://esahubble.org/images/potw2307a/), 13 February 2023. Credit ESA/Hubble & NASA, M. Sun. The published JPEG is used for framing and comparison only.

## Rendering

Run `python -I tools/combine_sdsscgb10189_laptop.py --layers` from the workshop in the composites environment. The comparison labels use Windows Segoe UI. North is 251.9° clockwise from up. The 0.03962 arcsec grid preserves WFC3 sampling. ACS has coarser native sampling at 0.05 arcsec. The SCI and WHT images share a common projection. Matched peaks reveal a residual ultraviolet shift of about five pixels. An affine refinement corrects this small offset and roll.

The ACS pair covers the frame. The F275W map covers about 94.8% with missing corners. Its contribution tapers inside the measured area and its layer is black outside. Local interpolation within each band handles isolated hits and very low weights. Optical light sets the main brightness and colour, with a synthetic middle channel. A pink accent follows the measured ultraviolet knots. An inverse hyperbolic sine stretch, signal-dependent smoothing, local contrast and soft highlight compression preserve dust and faint structure. Some background grain remains.

The 16-bit RGB master `hubble/out/hubble-3-filters.png` is accompanied by a preview, 16-bit greyscale filter layers and `central-comparison.jpg` showing a matched central crop. Use the FITS images for photometry.
