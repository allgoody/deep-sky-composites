# NGC 362 – Hubble globular cluster

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-362-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.56.0/ngc-362-hubble-layers.zip) (124 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

[ESA/Hubble potw1643a](https://esahubble.org/images/potw1643a/) credits ESA/Hubble & NASA. The 3156 × 3180 frame follows the published orientation at the native ACS scale of 0.05 arcsec per pixel. The release image is used only for registration and comparison.

## Observations

ACS/WFC programme 10005 visit 10 on 4 December 2003 provides F435W (1,360 s), F625W (460 s) and F658N (1,880 s). Each covers about 83.5% of the field. The lower-right corner falls outside this pointing. Programme 10775 visit 30 on 2 June 2006 provides F606W (610 s) and F814W (690 s) over the wider field. The corresponding 10-second FLC exposures are individual inputs to these stacks. They give a separate measurement for stars that saturate the longer exposures. Their exposure times are already counted in the stacks.

The recipe transforms weighted science signal using the FITS sky coordinates. Local phase correlations with the release image align the field to approximately one output pixel. Refining the supplementary images against F435W gives typical median relative offsets below 0.1 pixel. The two short images are separately distortion-corrected and registered against their own filter stacks. Median residuals are 0.04 pixel across 237 patches each.

## Colour and coverage

F435W drives blue, F625W and F658N supply warm light and their mixture gives an intermediate green. F606W and F814W provide a second colour mapping. This contributes 16% across supported interiors and increases through a 45-pixel transition near edges and in areas affected by charge bleed. The colour response can vary across that transition and individual stars can differ across epochs. A nonlinear stretch with a soft shoulder retains luminous giants and fainter cluster members. Fine streaks and imperfect colours remain near some saturated stars.

The masks record weak measurements, bright regions, use of the alternate pair and corrections in the two supplementary bands. In F606W, 42,431 positions use the short exposure, including 2,735 estimates from immediately adjacent valid short-exposure samples. In F814W, the corresponding counts are 46,930 and 2,716. Of the 313 remaining positions lacking a complete optical pair, 286 lack both supplementary measurements. Only missing values are estimated locally within their own stretched filter at a three-pixel radius, 292 in F606W and 307 in F814W. The control shows the original three reference bands without these corrections. This display product is unsuitable for precision photometry.

## Reproduction

Place the reference and programme 10005 exposures under `objects/ngc-362/hubble/src-images/`, the 10775 stacks in `supplement/` and both FLC files in `short/`. Run `python -I tools/combine_ngc362_laptop.py --reproject --control` and then `python -I tools/combine_ngc362_laptop.py --export`. The control, master and five display layers use 16-bit samples.

