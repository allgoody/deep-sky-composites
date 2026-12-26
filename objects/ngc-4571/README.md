# NGC 4571

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4571-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.31.0/ngc-4571-hubble-layers.zip) (126 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Inputs

Hubble WFC3/UVIS, programme 15654, visit 33. Five public MAST drizzled images supply F275W (2,190 s), F336W (1,110 s), F438W (1,050 s), F555W (670 s) and F814W (830 s). See `inputs-sha256.json` for their filenames and checksums.

## Display

This 4,000 × 3,860 RGB16 image preserves 0.03962 arcsec sampling. WCS registration and a small overall shift and roll align the field with the 2022 observatory release. A narrow edge trim excludes unexposed corners. Every pixel has positive weight in all five bands.

F814W, F555W and F438W supply red, green and blue and determine the intensity scale. F336W and F275W highlight ultraviolet sources in violet. Separate sky offsets and inverse hyperbolic sine stretches balance the bands. Adaptive smoothing reduces grain in faint regions. Local contrast brings out dust along the arms. Narrow outliers without a matching optical detection were replaced from their own band’s neighbours. A faint diagonal feature near the lower right edge appears in all three optical bands and remains visible. It may be a diffraction spike. Faint specks and colour gradients can remain and filtering can attenuate compact single-band sources. The five 16-bit grayscale layers are display stretches. Use the FITS files for photometry.

Private workflow: `tools/combine_104105_laptop.py 105 --project --export`.

## Reference

[Hubble Spies a Stunning Spiral, ESA/Hubble potw2212a](https://esahubble.org/images/potw2212a/) by ESA/Hubble & NASA, J. Lee and the PHANGS-HST Team. This 2022 image uses the same five filters and served as a framing and visual reference only.
