# NGC 5584 – Hubble WFC3/UVIS

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-5584-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.50.0/ngc-5584-hubble-layers.zip) (72 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a V/I control without F350LP.

The 3539 × 4016 RGB16 master uses three filters from programme 11570. The orientation of [ESA/Hubble potw1112a](https://esahubble.org/images/potw1112a/) is retained at 0.03962 arcsec per pixel. Credit NASA, ESA, A. Riess (STScI/JHU), L. Macri (Texas A & M University), and the Hubble Heritage Team (STScI/AURA). No reference pixels were used.

## Colour and luminance

Visit 36 on 8 March 2010 provided F555W (3600 s), F814W (2400 s) and F350LP (1250 s). The first two provide cool and warm colour respectively across the entire field. Green blends the two. F350LP is a broad long-pass filter. Its name refers to the blue cut-on, not a narrow ultraviolet measurement. It contributes 32 percent of the displayed luminance basis where supported. The V/I control omits this contribution.

The visit 36 long-pass exposure has a detector gap through the galaxy. A rotated F350LP exposure from visit 0C on 9 April 2010 adds another 1250 s. A fitted similarity correction over 61 matched patches aligns this exposure. After registration the residual global shift relative to the published framing was about 0.01 pixel on each axis. We subtract the overlap median offset of 0.00094 electrons per second from the second exposure before averaging with the relative weight maps. The two dates should not be used to infer changes in individual stars from this display.

The separate masks mark 113,801 samples supported by 0C alone, 1,714,886 by visit 36 alone and 1,558 with no usable long-pass measurement. The last group uses the V/I rendering alone. Its F350LP display layer remains zero there. Neither colour band requires substitution. Signal-dependent smoothing, nonlinear stretches and local contrast reveal the arm knots and compress bright cores. All three layers are registered 16-bit display images.

## Reproduction

Restore the four calibrated MAST DRCs to `hubble/src-images/` and its `supplement/` subdirectory using the recorded provenance and SHA-256 files, plus the reference JPEG. Run `python -I tools/combine_ngc5584_laptop.py --reproject --export` from the workshop. Outputs are under `hubble/out/`.
