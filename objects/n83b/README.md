# N83B · NGC 1748

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [n83b-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.27.0/n83b-hubble-layers.zip) (28 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Revision 2

A revised colour balance warms the gas, reducing the magenta cast of the shell while keeping the brightest knots near neutral. The filter measurements, framing and individual layers are unchanged.

Hubble WFPC2 · Large Magellanic Cloud · 3160 × 1570 pixels · 144 × 71 arcsec

The bright bubble at left lies amid a more extended field of glowing hydrogen cut by dark filaments. This view follows the [ESA/Hubble comparison heic0104a](https://esahubble.org/images/heic0104a/) with a small edge trim. The 28 March 2001 reference is credited to ESA, NASA & Mohammad Heydari-Malayeri (Observatoire de Paris, France). Only the FITS data contribute to our rendering.

## Observations

NASA/ESA HST programme 8247. The [observing paper](https://www.aanda.org/articles/aa/pdf/2001/23/aa1015.pdf) describes the two pointings. The names and SHA-256 digests of the seven MAST drizzle products are recorded in `hubble/src-images/week1-sha256.json`.

| Visit | Date | Camera on bubble | Filters and exposure times |
|---|---|---|---|
| 05 | 7 February 2000 | PC1 | F300W 56 s, F410M 200 s, F467M 140 s, F547M 40 s |
| 06 | 21 May 2000 | WF2 | F487N 1040 s, F502N 1200 s, F656N 1040 s |

North is 119.4° clockwise from up. The 0.045521 arcsec grid retains the native PC star sampling. The emission-line maps are from the wide chips with roughly 0.1 arcsec pixels. Their finer drizzle grid does not confer PC resolution.

## Method and outputs

Run `python -I tools/combine_n83b_laptop_v2.py --layers` in the workshop environment. Image coordinates and weights from the archive guide the reprojection. Common stars refine the small offset and roll between visits. Median residuals of the narrow filters relative to F487N are 0.29–0.32 output pixel across more than 300 matches per pair.

H-alpha, [O III] and H-beta supply the red, green and blue emission respectively. The display stretch balances the lines and warms the hydrogen tones. Local same-band interpolation handles isolated low-weight samples and outliers. Signal-dependent smoothing suppresses background grain. Soft highlight compression preserves the bright knots. Visit 05 covers about one third of the frame. It adds compact stellar signal corroborated by at least two filters and tapered inside measured coverage. Its layers have black outside the observed area. No filter supplies another's missing data.

The RGB16 master `hubble/out/v2/hubble-7-filters.png`, its preview and aligned 16-bit greyscale layers in `hubble/out/v2/layers/` are for visual review. Residual grain and some bright star saturation remain. Use the archive products for scientific measurements.
