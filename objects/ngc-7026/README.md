# NGC 7026 — the two lobes and faint filaments

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-7026-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.40.0/ngc-7026-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes MAST product identifiers, SHA-256 checksums and processing notes. The ZIP also includes one mask per filter. See the processing notes for the mask values.

Hubble programme 7501, visit 08, observed NGC 7026 on 7 July 1998 with the WFPC2 Planetary Camera. The [ESA/Hubble comparison image](https://esahubble.org/images/potw1222a/) is credited to ESA/Hubble & NASA, with acknowledgment to Linda Morgan-O'Connor. Its field guided the crop. All intensities come from calibrated [MAST](https://mast.stsci.edu/) observations.

The 677 × 630 image samples 0.05 arcsecond per pixel, slightly coarser than the Planetary Camera. North is 73.5° right of vertical. The nominal WCS required a translation to match the published field. Local correlations guided an additional offset in F502N of about 11.5 Planetary Camera pixels horizontally and 1.1 vertically. The strongest common features agree to a fraction of a pixel after alignment. F658N has fewer matching features.

- F502N, 520 s, emphasises [O III] in blue.
- F555W, 320 s, contributes visible broadband light mainly to green.
- F658N, 1100 s, emphasises [N II] in red.

White in each accompanying mask marks samples with at most 1.5% of the typical positive drizzle weight. These span 4.55%, 2.00% and 2.12% respectively, including narrow detector columns. Each band uses only its own nearby supported pixels for weighted interpolation. The longest distance to support is about 4.2 pixels. The masks flag uncertain structure in these areas.

Adaptive smoothing ranges from 0.49 pixel on bright detail to 2.85 pixels in the faintest sky. A nonlinear stretch, reduced colour in weak signal and broadband-dominated stars, and highlight compression preserve the bright centre. Faint outer filaments retain some mottling. This is a display rendering.

The RGB master and three registered grayscale layers are 16-bit PNGs. The layers show the stretched bands before colour mixing. To reproduce, restore the FITS files in `hubble/src-images/` using the product URLs and SHA-256 ledger, place the comparison JPEG at `hubble/src-images/official.jpg`, create `hubble/out/` and run `python -I tools/combine_ngc7026_laptop.py --reproject --export` from the workshop.
