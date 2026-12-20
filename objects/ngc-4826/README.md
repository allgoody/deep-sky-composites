# Black Eye Galaxy (M64, NGC 4826)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-4826-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.17.0/ngc-4826-hubble-layers.zip) (110 MB). Each grayscale layer shows one stretched filter on the master image grid.

The dark crescent crosses the inner disc, with young blue associations scattered along its edges. This 4032 × 3483 composite covers about 2.66 × 2.30 arcminutes at 0.03962 arcseconds per pixel. North is 142.9° clockwise from up.

## Observations

PHANGS-HST programme 15654, Hubble WFC3/UVIS visit 37. The five calibrated MAST products share a common sky grid. Observation dates, integration times, programme and investigator were checked against archive headers on 20 December 2026.

| Archive file | Start date (UTC) | Seconds | Band and display colour |
|---|---|---:|---|
| `hst_15654_37_wfc3_uvis_f275w_idxr37_drc.fits` | 2020-01-31 | 2190 | F275W, near-ultraviolet light of hot stars, deep blue |
| `hst_15654_37_wfc3_uvis_f336w_idxr37_drc.fits` | 2020-01-30 | 1110 | F336W, near-ultraviolet U band, blue-cyan |
| `hst_15654_37_wfc3_uvis_f438w_idxr37_drc.fits` | 2020-01-30 | 1050 | F438W, blue stellar light, blue with some green |
| `hst_15654_37_wfc3_uvis_f555w_idxr37_drc.fits` | 2020-01-30 | 670 | F555W, visible V band, green |
| `hst_15654_37_wfc3_uvis_f814w_idxr37_drc.fits` | 2020-01-30 | 836 | F814W, red and near-infrared stellar light, red |

## Processing

Place the FITS files in `objects/ngc-4826/hubble/src-images/` and run `python -I tools/combine_ngc_4826.py --layers` with NumPy, OpenCV and Astropy. The script rotates the combined science planes at native scale and uses the weight maps to exclude invalid samples. A local median test reduces sharp cosmic-ray hits. In a thin strip at the upper left, strong outliers are located using the nearby sky scatter in the same band and replaced with local background estimates. The faintest point sources here are less certain. Gentle smoothing is strongest on the noisier ultraviolet images. Each filter receives its own inverse hyperbolic sine stretch before mixing. Local contrast adjustment reveals the structure of the dust lane, and a smooth highlight roll-off keeps detail in the nucleus. The 16-bit greyscale layers use the same sky grid as the master.

The [ESA/Hubble comparison image](https://esahubble.org/images/potw2108a/) uses the same five bands. Our master uses only the science images, without AI colourisation or enlargement. The individual colours represent relative filter strengths. A little grain remains in the faint outer disc.

## Viewing

From the upper left, the nucleus is near (2010, 1690). Follow the dust lane through (2460, 1600) to the blue knots near (1570, 2740). For a 3840 × 2160 frame, keep at least 2560 × 1440 source pixels in view, about 1.57× from a full-width framing.

Data: NASA/ESA Hubble Space Telescope, programme 15654 (PI Janice Lee), from MAST/STScI. Processing: Mind Margins.
