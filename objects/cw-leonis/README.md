# CW Leonis (IRC +10216) — June 2011

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [cw-leonis-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.39.0/cw-leonis-hubble-layers.zip) (15 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source URLs and SHA-256 checksums.

Light scattered through the carbon star’s dust reveals nested arcs. The single-epoch rendering keeps observations taken together on 4 June 2011. The [ESA/Hubble image heic2112a](https://esahubble.org/images/heic2112a/) includes an additional 986 nm Y band. Its green highlights and changing details may differ. Reference credit goes to ESA/Hubble & NASA, T. Ueta, H. Kim.

## Observations

HST WFC3/UVIS programme 12205, visit 01, target CW-LEO. The two public Hubble Advanced Products are [F606W](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_12205_01_wfc3_uvis_f606w_ibi901_drc.fits) with 5,407 seconds and [F814W](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_12205_01_wfc3_uvis_f814w_ibi901_drc.fits) with 1,974 seconds as recorded in their FITS headers. Their MAST observation IDs are 26580211 and 26580212 respectively.

The image measures 3,454 × 3,206 pixels at the native 0.03962 arcseconds per pixel. North is 157.8 degrees clockwise from up. Weight-normalized resampling uses the celestial header geometry and a translation fitted to 76 compact sources. The F814W field had an offset of −8.86, +1.51 pixels. After correction a second pass over 78 matches gives median residuals of +0.02 and −0.01 pixels. The frame excludes 162 columns on the right, where shallow F814W coverage produces conspicuous detector artifacts, and seven rows at the bottom. Both filters have positive weight everywhere retained.

## Display and limits

F606W supplies the blue layer and F814W the red layer. A green blend favours the shorter band. Adaptive smoothing reduces low-signal noise. Logarithmic local contrast and separate nonlinear display curves separate the arcs from the bright centre. A colour-ratio adjustment distinguishes compact, less red sources from dust. The two grayscale layers precede the final colour balance and lightness contrast. The official image serves only as a visual reference.

The brightest stars have clipped peaks. Low-weight portions of the chip gap cross the centre, and some detector noise, streaks and isolated hits remain. Treat these colours and relative brightness as a display rendering. They are unsuitable for photometry.

The private workshop uses tools/fetch_laptop_139_147.py and tools/combine_cwleonis_laptop.py with --reproject --export. The source ledger records SHA-256 digests, and products.json identifies the exact observations, filenames and reference.
