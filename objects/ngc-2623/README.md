# NGC 2623

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2623-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.14.0/ngc-2623-hubble-layers.zip) (24 MB). Each grayscale layer shows one stretched filter on the master image grid. The included layers.json gives the mixing recipe.

Hubble ACS/WFC, programme 9735 (PI Brad Whitmore), observed 2004-02-06.

Master `hubble-3-filters.png`, 3978 x 1822 pixels at approximately 0.05 arcseconds per pixel. North points about 45 degrees left of vertical. Positions below use pixels from the top left.

| Filter | Signal | Display colour | Seconds | Archive product |
|---|---|---|---:|---|
| F435W | Blue starlight | Blue | 3729.9 | `hst_9735_32_acs_wfc_f435w_j8st32_drc.fits` |
| F555W | Visible continuum | Green | 1206 | `hst_9735_32_acs_wfc_f555w_j8st32_drc.fits` |
| F814W | Red and near-infrared starlight | Red | 2460 | `hst_9735_32_acs_wfc_f814w_j8st32_drc.fits` |

## Processing and comparison

The calibrated drizzled science planes were registered, sky-subtracted and scaled with PHOTFLAM. Cross-filter checks suppress cosmic rays. An asinh stretch, signal-dependent smoothing and a shared luminance preserve structure. Each filter contributes one fixed colour. The stretched 16-bit grayscale layers and the mixing recipe in `layers/layers.json` reproduce the master pixel for pixel. These are display layers, unsuitable for photometry.

Compared with [ESA/Hubble potw1742a](https://esahubble.org/images/potw1742a/). The reference defines the framing. All displayed light comes from the science planes.

Both tidal tails, blue clusters (1730, 600) and the central dust structure (1990, 830) match the reference. The top 88 rows of the registered field were excluded because of incomplete coverage. The sky is darker, the knots bluer and the centre warmer. Small isolated low-weight pixels remain, and the faint ends of the tails show colour noise at native resolution. Avoid a tight zoom into the tip near (2990, 380). Limit a 4K push to about 1.4 screen pixels per source pixel.

From the workshop root run `python -I tools/combine_ngc2623.py --layers`.

Data: Hubble ACS/WFC, programme 9735 (PI Brad Whitmore), from MAST/STScI. Processing: Mind Margins.
