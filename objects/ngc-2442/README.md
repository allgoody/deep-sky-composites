# NGC 2442 (Meathook Galaxy)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2442-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.18.0/ngc-2442-hubble-layers.zip) (98 MB). Each grayscale layer shows one stretched filter on the master image grid.

The bright nucleus on the left and blue clusters along the crooked spiral arm on the right share this Hubble field. A dark dust lane winds down the outside of the arm. For a held 4K frame keep at least 2560 x 1440 source pixels in view to limit display scaling to 1.5x.

The 5350 x 2850 master samples 0.03962 arcseconds per pixel. North is 73.4 degrees clockwise from up. The [ESA/Hubble comparison potw2033a](https://esahubble.org/images/potw2033a/) uses a wider field. Our matching crop starts 10 pixels from the left and 1206 pixels from the top of the published frame. It excludes the detector-gap intersection above the arm. Every pixel has coverage in all four filters.

## Hubble data

NASA/ESA Hubble Space Telescope, WFC3/UVIS programme 14611 (PI Or Graur), via MAST/STScI. Programme, visits, filter IDs and integration times checked in MAST and the archive headers on 20 December 2026. Each visit uses four calibrated products, `hst_14611_<visit>_wfc3_uvis_<filter>_id69<visit>_drc.fits`, with two-digit visit numbers and lowercase filter IDs.

| Visit | Date (UTC) | F438W (s) | F555W (s) | F625W (s) | F814W (s) |
| --- | --- | ---: | ---: | ---: | ---: |
| 01 | 2016-11-08 | 1266 | 1395 | 1266 | 1266 |
| 03 | 2017-02-16 | 1266 | 1266 | 1329 | 1329 |
| 05 | 2017-05-04 | 1266 | 1266 | 1329 | 1329 |
| 07 | 2017-08-06 | 1266 | 1395 | 1266 | 1266 |

## Processing

Run `python -I tools/combine_ngc_2442.py` from the workshop root with Astropy, NumPy and OpenCV. Place the 16 files in `objects/ngc-2442/hubble/src-images/`.

The script rotates and registers the visits using the celestial coordinate headers and residual shifts measured on the sky images. Exposure weights exclude invalid pixels. Median sky offsets are matched within each band. A feathered mean combines overlapping visits, with less weight near detector edges. The four epochs differ in depth and were observed months apart, so a moving or variable source can look different from a single exposure. Residual changes in noise and sky level may be visible near the boundaries.

F438W supplies blue, F555W green with some blue, F625W red and green, and F814W red. A signal-dependent blur reduces grain in dim regions. An inverse hyperbolic sine stretch and smooth highlight roll-off preserve texture through the bright centre. A cross-band check suppresses sharp single-filter anomalies. The four 16-bit greyscale display layers share the colour master's grid.

Processing by Mind Margins. All science pixels come from the Hubble observations. No AI processing, enlargement or observatory reference pixels were used.
