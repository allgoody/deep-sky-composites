# NGC 2841 — a flocculent spiral in Ursa Major

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2841-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.43.0/ngc-2841-hubble-layers.zip) (76 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The ZIP includes a close-up.

Hubble resolves individual knots of recent star formation and dark dust lanes around a bright, smooth nucleus. The pink patches emphasize excess emission in a narrow filter that passes hydrogen alpha and nearby nitrogen lines. They serve as a visual guide. Use the science arrays for measurements.

## Data and alignment

WFC3/UVIS programme 11360. Visit R1 on 7 January 2010 supplies F336W (2,268 s) and F657N (1,811 s). Visit R2 on 5 January 2010 supplies F547M (1,382 s) and F814W (1,412 s). The shorter R1 F814W frame (400 s) was inspected and excluded because a detector gap cuts across the disc and cosmic rays remain visible. It is listed in the recovery ledger for traceability.

The reduction remaps each science array and its support weights to a 3,870 × 3,030 grid at 0.04 arcseconds per pixel. North points 84.4° left of vertical. Registration between F547M and F657N was checked on 55 matched features, with median residuals below 0.1 pixel along each axis. The footprint was checked independently against the [published view](https://esahubble.org/images/heic1104a/). Its JPEG supplies no light to the composite.

## Rendering

F547M and F814W set the lightness and warm colour balance. F336W contributes blue, and the F657N contribution emphasizes material brighter than a scaled optical continuum. A nonlinear stretch protects the nucleus. Small-scale contrast brings out the lanes, with smoothing in faint regions. Each layer has an independent display stretch. Black in each binary mask identifies samples replaced by nearby same-filter estimates after checking for conspicuous bright spikes. The masks flag 373 F336W, 61 F547M, 294 F657N and 35 F814W samples. Each of the four selected images covers the full output grid. Individual hot pixels, saturated stars and changes between visits can still affect small features.

## Reproduction and credits

Use the SHA-256 and provenance ledgers to restore the three R1 products in `hubble/src-images/`, the R2 F547M product under `supplement/` and R2 F814W under `red/` there. Save the ESA comparison there as `official.jpg`. From the workshop root run `python -I tools/combine_week2_208_224.py 224 --stage --render --export`.

Comparison credit NASA, ESA and the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration. Acknowledgment M. Crockett and S. Kaviraj (Oxford University, UK), R. O'Connell (University of Virginia), B. Whitmore (STScI) and the WFC3 Scientific Oversight Committee.
