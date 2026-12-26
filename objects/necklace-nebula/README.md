# Necklace Nebula — PN G054.2−03.4

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [necklace-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.44.0/necklace-nebula-hubble-layers.zip) (12 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Six Hubble WFC3/UVIS filter stacks from programme 12675, visit 01, 2 July 2011. The MAST drizzle products span F438W (240 s), F502N (2000 s), F555W (180 s), F656N (2000 s), F658N (2000 s) and F814W (120 s). See `hubble/src-images/provenance.json` for URLs, archive IDs, sizes and SHA-256.

Rebuild with `python -I tools/combine_necklace_laptop.py --reproject --export` from the lab root with the archived science files and reference in place. The 1969 × 2481 RGB16 PNG and six stretched monochrome layers retain 0.03961 arcsec sampling. WCS registration and a common similarity correction from 35 matched stars set the framing. North is about 3° left of up. Median stellar offsets relative to F656N stay below 0.05 pixel on each axis for all five other bands. The trim removes 14 columns on the left and 46 on the right, retaining the distant red patches and full six-band support.

Blue through red follow wavelength. F438W and F502N supply blue and some green, F555W mostly green, Hα green and red, [N II] mainly red and F814W red. A local median replaces isolated high residuals in just one filter using samples in that filter only. White in the six `masks/*-hits.png` files marks the affected area including a one-pixel margin. Weighted multiscale smoothing suppresses faint sky noise. Where [N II] and Hα both rise, a soft colour adjustment separates the pink knots from the green centre. Per-filter asinh and tanh stretches, a diffuse midtone lift, local detail and a soft shoulder keep the knots distinct. Some sky grain and bright-star saturation fringes remain. Display colours and stretched layers are unsuitable for photometry.

[Published comparison](https://esahubble.org/images/potw2117a/) credited to ESA/Hubble & NASA, K. Noll. The reference serves only for framing and comparison.
