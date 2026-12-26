# NGC 298

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-298-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.39.0/ngc-298-hubble-layers.zip) (27 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source URLs and SHA-256 checksums. Read the mask notes below for direct coverage and interpolated samples. The ZIP also includes one mask per filter. See the processing notes for the mask values.

The diagonal, blue-flecked galaxy in the upper right is NGC 298. The archive target name SN1986K identifies the host field. This view makes no claim to show a supernova.

## Source and credit

Hubble ACS/WFC, programme 17070 visit 13, 30 October 2022. The [MAST archive](https://mast.stsci.edu/) supplies public drizzled, charge-transfer-corrected products. The source ledger lists the filenames and SHA-256 hashes. The corresponding [ESA/Hubble release potw2322a](https://esahubble.org/images/potw2322a/) is credited to ESA/Hubble & NASA, C. Kilpatrick. Its published geometry informed the framing. Both colour and brightness come from the FITS files.

| Filter | Exposure | MAST observation | Display role |
| --- | ---: | --- | --- |
| F555W | 760 s | 99617477 | Blue and green |
| F814W | 780 s | 99617478 | Red and green |

## Reduction

The master is 3644 × 2818 pixels at 0.05 arcsec per pixel. North lies 44.6° right of vertical. Both bands share the same astrometric grid. We reprojected each using its weight map and cropped the uneven edges. The offset exposures bridge the detector gap, with lower depth across a narrow stripe.

In F814W a diagonal streak crosses the left half of the field. Its residual profile was estimated along the track after clipping bright sources. We subtracted only the positive excess above nearby sky. Small unsupported samples, outliers inconsistent with the other band and one narrow detector-column streak in the shallow stripe were replaced from local neighbours in the same band. Black in each binary mask marks these replacements. F555W has 62,482 replaced samples (0.61%), F814W 27,087 (0.26%). The masks record sample replacements, excluding additive sky and streak subtraction. Faint residuals may remain.

The RGB16 display combines the two bands with an asinh luminance stretch, softer noise in shadows, a smoothly varying colour ratio and compressed highlights. Green is mixed from both filters. The two grayscale 16-bit layers show the individually stretched signals. The result is intended for visual interpretation. Bright stellar cores may be saturated in the source data.

The workshop command is `python -I tools/combine_week2_145_155.py 155 --stage --render --export`.
