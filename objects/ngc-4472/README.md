# NGC 4472 · Messier 49

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4472-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.36.0/ngc-4472-hubble-layers.zip) (65 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values. An additional mask marks estimated colour in the RGB composite.

The brightness of this elliptical galaxy falls slowly from a small luminous nucleus. The broad diffuse halo extends beyond the field. Small star clusters and background galaxies appear throughout the halo.

## Observations

Six calibrated Hubble drizzle products from MAST total 1,191,928,320 bytes. The file names and SHA-256 digests are recorded in `hubble/src-images/week1-sha256.json`.

- ACS/WFC programme 9401 visit 01, 19 June 2003. F475W 750 s and F850LP 1210 s cover 98.2% each.
- WFC3/IR programme 11712 visit 15, 17 July 2010. F110W 1320 s and F160W 1021 s cover roughly 58.6% each.
- WFPC2 programme 11209 visit 05, 17 May 2008. F555W 4400 s, 60.4% coverage.
- ACS/WFC programme 12523 visit 08, 1 March 2013. F814W 5237 s, 50.2% coverage.

## Rendering

Run `tools/combine_ngc4472_laptop.py --layers` with the workshop environment. Weighted WCS reprojection and affine corrections from matching sources place the data on a common 0.05 arcsec per pixel grid. North is 114.7 degrees right of vertical. A 52-pixel trim at top and bottom removes unsupported outer edges. The final image is 3725 × 2982. Registration scatter on matched patches is about 0.14 pixel per axis or better. Source brightness and position can vary between epochs.

F475W and F850LP supply the main colour and brightness. The infrared pair contributes to the red tones in the central area. The display uses exposure scaling, isolated spike rejection, gentle smoothing of faint noise, a logarithmic stretch and a soft highlight rolloff.

### Detector gap

The 2003 detector gap crosses the image just below the nucleus. Measured F555W brightness covers the left end, the infrared pair covers the middle, and F814W covers the right end. Background levels match the neighbouring optical strips. Only the diffuse colour is estimated from the surrounding field. Compact excess light in the gap contributes neutrally to all channels. The coarser infrared sampling is visible at high magnification.

The RGB16 master, preview, six individual 16-bit display layers and masks are in `hubble/out/`. White pixels in each filter mask show measured support before isolated bad-pixel correction. White in `masks/colour-estimate.png` marks the region using estimated diffuse colour, 1.79% of the frame.

## Review

The [ESA/Hubble comparison](https://esahubble.org/images/potw1911a/) uses the two primary ACS and two infrared bands. The nucleus, bright star above the nucleus and smaller sources align. The outer light is a little darker and the background smoother. Some noise, small colour residuals and detector texture remain. At 4K the wide frame preserves the radial gradient. A slow 1.5× drift from the nucleus (1870, 1480) toward the star (2290, 580) preserves the surrounding field. At 2× individual faint sources soften. Coordinates begin at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA, J. Blakenslee, P Cote et al. (as credited in the image metadata).
