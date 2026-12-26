# NGC 4486 | Messier 87

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4486-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.31.0/ngc-4486-hubble-layers.zip) (4 MB). Each grayscale layer shows one stretched filter on the master image grid.

The blue-violet jet extends diagonally from the bright nucleus through the warm stellar halo. This private composite uses four calibrated Hubble WFC3/UVIS measurements from programme 16894, visit 01, 17 March 2022. The exposure times are 1314 s (F275W), 964 s (F390W), 1044 s (F606W) and 698 s (F814W). Product names and SHA-256 digests are recorded in hubble/src-images/week1-sha256.json.

## Framing and colour

[A cosmic searchlight, ESA/Hubble opo0020a](https://esahubble.org/images/opo0020a/) was released on 6 July 2000. Credit The Hubble Heritage Team (STScI/AURA) and NASA/ESA. The archived comparison JPEG is used solely for visual review. Observing dates, bandpasses and sampling differ. The image does not identify individual transient sources.

The 778 x 812 output retains 0.03962 arcsec per pixel, with north 65.82 degrees to the right of up. Science and weight maps are projected onto the comparison field. F275W and F606W cover the complete field. F390W and F814W each lose about 4.55% to the detector gap, crossing the jet. Their contributions taper to zero at missing coverage. The composite uses the two directly measured bands there. The gap stays black in each affected individual layer. Visit 02 is about 100 days later and is excluded to preserve a single epoch.

The warm continuum combines F606W and F814W. Ultraviolet and violet excess over the continuum adds the blue jet. Local outlier tests reject likely detector hits. Compact bright UV-only events without a corroborating visible peak are suppressed, so use the archive data for photometry and transient studies. Intensity-dependent smoothing, modest local contrast and a soft highlight curve preserve the knots and nucleus. The grayscale layer stretches are independent display exports.

## Reproduce

Run the workshop environment's Python with `-I tools/combine_ngc4486_laptop.py --layers` from composites-lab. The hubble/out folder contains the RGB16 hubble-4-filters.png, preview.jpg and four registered grayscale 16-bit PNGs in layers.
