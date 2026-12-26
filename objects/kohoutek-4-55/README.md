# Kohoutek 4-55 — oxygen core and nitrogen shell

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [kohoutek-4-55-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.40.0/kohoutek-4-55-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes MAST product identifiers, SHA-256 checksums and processing notes.

Hubble programme 11956, visit 91, observed this planetary nebula on 4 May 2009 using WFPC2. The [published reference](https://esahubble.org/images/opo0921a/) is credited to NASA, ESA and the Hubble Heritage Team (STScI/AURA), with acknowledgment to R. Sahai and J. Trauger (Jet Propulsion Laboratory). The image uses calibrated [MAST](https://mast.stsci.edu/) observations. The published image served only for framing and comparison.

The 612 × 702 field covers 61.2 × 70.2 arcseconds at the Wide Field camera sampling of 0.1 arcsecond per pixel, with north 57° left of vertical. Four subsamples integrate the finer drizzle grid for each output pixel. Five field stars guided small shifts relative to F502N. Sampling offsets were (+0.35, +0.12) for F656N and (+1.72, +1.78) for F658N, in output pixels. All three cover the field.

- F502N, 1800 s, maps [O III] to blue with some green to show the inner structure.
- F656N, 1840 s, maps Hα mainly to green.
- F658N, 1880 s, maps [N II] mainly to red.

The processing suppresses isolated sharp positive outliers without a second band detection using the same band's local median. Adaptive smoothing protects the bright ridges while reducing grain in the outer shell. An asinh stretch, controlled colour mixing and highlight compression separate the turquoise cavity and golden rim. The faintest parts remain mottled and small isolated features are uncertain. This is a display rendering.

The RGB master and three registered grayscale layers are 16-bit PNGs. The layers show the stretched bands before colour mixing. To reproduce, restore the FITS files in `hubble/src-images/` using the product URLs and SHA-256 ledger, create `hubble/out/`, place the comparison JPEG at `hubble/src-images/official.jpg`, and run `python -I tools/combine_kohoutek455_laptop.py --reproject --export` from the workshop.
