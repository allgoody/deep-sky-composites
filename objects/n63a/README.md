# N63A (DEM L243)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [n63a-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.17.0/n63a-hubble-layers.zip) (3 MB). Each grayscale layer shows one stretched filter on the master image grid.

Three narrow bands reveal a supernova remnant in the Large Magellanic Cloud. The compact bright shock lies above centre, with smaller knots to the lower right. The master has 867 x 658 pixels at 0.1 arcseconds per pixel, matching the [ESA/Hubble field heic0507a](https://esahubble.org/images/heic0507a/). For a 4K composition use an inset to preserve detail.

## Hubble data

NASA/ESA Hubble Space Telescope, WFPC2 programmes 6698 and 8110 (PI You-Hua Chu), from MAST/STScI.

| Science mosaic | Start date (UTC) | Integration | Display |
| --- | --- | ---: | --- |
| hst_8110_04_wfpc2_pc_f502n_u5eg04_drz.fits | 2000-09-12 | 2400 s | F502N, oxygen, blue and green |
| hst_6698_03_wfpc2_pc_f656n_u3me03_drz.fits | 1997-10-08 | 1000 s | F656N, hydrogen, mostly green |
| hst_6698_03_wfpc2_pc_f673n_u3me03_drz.fits | 1997-10-08 | 1200 s | F673N, sulphur, mostly red |

## Processing

Run `python -I tools/combine_n63a.py` in the workshop with NumPy, OpenCV and Astropy. Place the mosaics in `objects/n63a/hubble/src-images/`. WCS registration and small residual shifts align the observations. The script uses exposure weights, locally interpolates isolated missing samples within each filter, and area-averages the rectified grids to the wide-field detector scale. It suppresses sharp outliers, smooths low-signal areas and applies inverse hyperbolic sine stretches and mild local sharpening.

Our sky is darker and cooler than the published comparison. Differences in observing date and residual registration can affect stellar colours. The three aligned 16-bit display layers are unsuitable for quantitative line ratios. Only the science mosaics contributed image pixels.

Processing by Mind Margins.
