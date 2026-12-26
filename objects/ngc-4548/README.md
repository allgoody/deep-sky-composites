# NGC 4548 (Messier 91)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4548-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.30.0/ngc-4548-hubble-layers.zip) (124 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Inputs

Hubble WFC3/UVIS, programme 15654, visit 31. Five public MAST drizzled images supply F275W (2,190 s), F336W (1,110 s), F438W (1,050 s), F555W (670 s) and F814W (830 s). See `inputs-sha256.json` for their filenames and checksums.

## Display

This view concentrates on the bar and inner spiral arms. It excludes the outer disc. The 4,010 × 3,880 RGB16 master preserves 0.03962 arcsec sampling. WCS registration and an overall translation and roll measured from field features reproduce the observatory orientation. The field is slightly narrower than the 4,086 × 3,948 reference to avoid unexposed corners. Every pixel has positive weight in all five bands.

F814W, F555W and F438W supply the red, green and blue components and the main intensity scale. F336W and F275W contribute violet highlights where ultraviolet emission stands out against the optical light. Separate sky offsets and inverse hyperbolic sine stretches balance the bands. Adaptive smoothing reduces grain in faint regions. Local contrast brings out dust along the bar. Narrow outliers without a matching optical detection were replaced from their own band’s neighbours. A few residual specks may remain and faint single-band sources may be attenuated. The five 16-bit grayscale layers are display stretches. Use the FITS files for photometry.

Private workflow: `tools/combine_9899_laptop.py 99 --project --export`.

## Reference

[Spiral Snapshot, ESA/Hubble potw2215a](https://esahubble.org/images/potw2215a/) by ESA/Hubble & NASA, J. Lee and the PHANGS-HST Team. The observatory image served as a framing and visual reference only.
