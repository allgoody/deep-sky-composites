# NGC 6052

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-6052-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.14.0/ngc-6052-hubble-layers.zip) (24 MB). Each grayscale layer shows one stretched filter on the master image grid. The included layers.json gives the mixing recipe.

Hubble WFC3/UVIS, programme 14066 (PI Angela Adamo), observed 2016-08-04.

Master `hubble-5-filters.png`, 2449 x 1940 pixels at approximately 0.03962 arcseconds per pixel. North points about 45 degrees left of vertical. Positions below use pixels from the top left.

| Filter | Signal | Display colour | Seconds | Archive product |
|---|---|---|---:|---|
| F336W | Near-ultraviolet starlight | Violet | 6480 | `hst_14066_05_wfc3_uvis_f336w_icx105_drc.fits` |
| F438W | Blue starlight | Blue | 2370 | `hst_14066_05_wfc3_uvis_f438w_icx105_drc.fits` |
| F555W | Visible continuum | Green | 956 | `hst_14066_05_wfc3_uvis_f555w_icx105_drc.fits` |
| F665N | Narrow red band including emission from ionised gas | Orange-red | 1821 | `hst_14066_05_wfc3_uvis_f665n_icx105_drc.fits` |
| F814W | Red and near-infrared starlight | Red | 1520 | `hst_14066_05_wfc3_uvis_f814w_icx105_drc.fits` |

## Processing and comparison

The calibrated drizzled science planes were registered, sky-subtracted and scaled with PHOTFLAM. Cross-filter checks suppress cosmic rays. An asinh stretch, signal-dependent smoothing and a shared luminance preserve structure. Each filter contributes one fixed colour. The stretched 16-bit grayscale layers and the mixing recipe in `layers/layers.json` reproduce the master pixel for pixel. These are display layers, unsuitable for photometry.

Compared with [ESA/Hubble potw1909a](https://esahubble.org/images/potw1909a/). The reference defines the framing. All displayed light comes from the science planes.

The upper chain of young clusters (1100, 670), dust lanes (944, 1080) and bright centre (1114, 1012) match the reference. Revision 2 uses less green and narrow-band emphasis, more weight on near-infrared starlight, and a stronger ultraviolet contribution to the blue knots. Local luminance contrast at 1.85, 6 and 26 pixels separates the dust lanes from the luminous centre. The sky is darker than in the reference. The central dust is warmer and the outer blue knots are slightly paler. The F555W chip boundary had severe particle contamination, cleaned by rejecting isolated, single-filter spikes. Three zero-weight F555W pixels and residual colour around the saturated star (1799, 214) limit inspection of individual points. The narrow band also contains continuum. Limit a 4K push to about 1.5 screen pixels per source pixel.

From the workshop root run `python -I tools/combine_ngc6052_v2.py --layers`.

Data: Hubble WFC3/UVIS, programme 14066 (PI Angela Adamo), from MAST/STScI. Processing: Mind Margins.
