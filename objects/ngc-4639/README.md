# NGC 4639 – four Hubble bands

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4639-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.50.0/ngc-4639-hubble-layers.zip) (133 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up and a measured-only control.

The 3,538 × 3,450 px RGB16 image shows the spiral at 0.03962 arcsec per pixel. [ESA/Hubble potw1541a](https://esahubble.org/images/potw1541a/), credit ESA/Hubble & NASA, provided the reference field and visual comparison. The master uses only Hubble measurements.

## Inputs and alignment

All four MAST products come from programme 11570 visit 23 on 7 August 2009. WFC3/UVIS supplied F350LP (400 s), F555W and F814W (800 s each). WFC3/IR supplied F160W (5,379 s). WCS projection with a small similarity correction for F160W gave median offsets of 0.44 output pixel across 465 matching sources. The optical bands agree to about 0.2 pixel. The reference-sized grid was trimmed 48 pixels on each side, 185 above and 165 below to retain infrared measurements along the full optical detector gap.

## Coverage and limitations

White filter masks mark missing or very weak samples. The fraction retained for F350LP, F555W, F814W and F160W is respectively 99.02%, 99.09%, 99.08% and 88.22%. Missing values remain black in the grayscale 16-bit display layers. Where only F350LP is weak the display uses F555W for the short-wavelength contribution.

* The F555W or F814W mask excludes 112,316 samples, mostly in a vertical UVIS detector gap. An additional 2,699 pixels in a dark horizontal detector trail have inconsistent optical signal. The trail has its own mask. F160W measures the brightness throughout both regions, at lower angular resolution. Its local scale is estimated from overlapping optical and infrared brightness. Colour comes from nearby supported optical measurements. White in `estimated-colour.png` marks these 115,015 pixels (0.94%). A 13-pixel transition blends into measured optical colour at the edges. Some softness and texture variation remain.
* The bright foreground star shows horizontal charge bleed in all optical bands. The display softens 2,394 samples (0.020%) in the flanking streak using vertical interpolation within each band. White in `bleed.png` locates them. The saturated centre and diagonal diffraction remain. The centre has no recoverable detail and faint horizontal residuals persist.
* The 3,538 × 3,450 px `measured-only.png` control leaves optical gaps black and retains the original trail and bleed. The 750 × 230 px `star-check.jpg` shows the star before and after the correction. The 1,660 × 1,170 px `detail.jpg` shows the central dust lanes.

F350LP, F555W and F814W determine optical brightness and the cool-to-warm palette. Infrared adds up to 10.5% where optical measurements exist. Adaptive smoothing, nonlinear compression and local contrast emphasize faint arms. The images are for display, unsuitable for photometry.

## Recovery

Restore the three UVIS files to `hubble/src-images/` and the IR file to its `supplement/` subfolder using the corresponding provenance and SHA-256 records. From the workshop root run `python -I tools/combine_week2_275_279.py 279 --stage --force --render --export`. Outputs are in `hubble/out/`.
