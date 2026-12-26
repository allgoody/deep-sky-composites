# NGC 2787 — concentric lanes of dust

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2787-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.43.0/ngc-2787-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The central field of this lenticular galaxy comes from Hubble WFPC2 programme 6633, visit 03 on 29 January 1999. The [published reference](https://esahubble.org/images/opo0207a/) is credited to NASA / ESA and The Hubble Heritage Team. It guided the display and comparison. All intensities come from calibrated [MAST](https://mast.stsci.edu/) observations.

The 729 × 722 field uses the Planetary Camera scale of 0.04554 arcsecond per pixel. North is 125.1° left of vertical. The comparison crop omits 24 columns at left and 14 rows at the bottom to avoid the unsupported detector corner. World coordinate projection and subpixel corrections bring the median relative offsets below 0.1 pixel on 13 matched blue patches and eight matched near-infrared patches.

- F450W, 2300 seconds, supplies blue light.
- F555W, 1000 seconds, supplies green light.
- F814W, 730 seconds, supplies red light.

The F450W mask marks one low-weight sample interpolated from surrounding pixels in that band. The F555W-hits mask identifies 605 samples, including margins, around sharp peaks without counterparts in the other two filters. A same-band median suppresses those residuals. The nucleus is clear of both masks. Compact sources visible in one band alone may be attenuated.

Adaptive smoothing and an asinh stretch bring out the faint outer glow. Local contrast and reduced colour noise separate the dust arcs, while a soft highlight rolloff retains structure in the luminous nucleus. The master and three registered grayscale layers are 16-bit PNGs. Layers show the stretches before colour mixing and local contrast.

To reproduce, restore the FITS products to `hubble/src-images/` using the recorded URLs and SHA-256 hashes, place the 753 × 736 comparison JPEG there as `official.jpg`, and run `python -I tools/combine_ngc2787_laptop.py --reproject --export` from the workshop. The private centre comparison shows the rendering at left and the published field at right.
