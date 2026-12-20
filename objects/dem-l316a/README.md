# DEM L316A (shell A)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [dem-l316a-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.17.0/dem-l316a-hubble-layers.zip) (81 MB). Each grayscale layer shows one stretched filter on the master image grid.

This field shows the curved filaments of a supernova remnant in the Large Magellanic Cloud. The 3908 x 3589 master samples 0.03962 arcseconds per pixel. The lower arc runs across the bottom of the frame. The right-hand rim and its bright stars are useful details for a closer view.

## Hubble data

NASA/ESA Hubble Space Telescope, WFC3/UVIS programme 13282, visit 06 (PI You-Hua Chu), from MAST/STScI. Files use the pattern `hst_13282_06_wfc3_uvis_<filter>_icco06_drc.fits` with lowercase filter identifiers.

| Filter | Start date (UTC) | Integration | Display |
| --- | --- | ---: | --- |
| F475W | 2013-09-20 | 1070 s | Blue |
| F555W | 2013-09-21 | 1137 s | Green |
| F656N | 2013-09-21 | 1350 s | Red with weaker green and blue |
| F814W | 2013-09-21 | 1070 s | Red |

## Processing

Run `python -I tools/combine_dem_l316a.py` in the workshop with NumPy, OpenCV and Astropy. Put the files in `objects/dem-l316a/hubble/src-images/`. WCS registration and exposure weights define the shared field. The [ESA/Hubble comparison](https://esahubble.org/images/potw1630a/) is trimmed by 58 columns on the left and 152 rows at the top to match the master.

A diagonal streak visible in F555W alone crosses the lower right. The script measures the median excess across the streak relative to the surrounding F555W sky and subtracts its profile. Faint residuals may remain. Smoothing varies with brightness for the broadband images. The hydrogen layer is smoothed and attenuated at bright stars before colour mixing. All four 16-bit display layers share the same grid. The colour stretch is intended for visual use only.

Processing by Mind Margins. All image data come from the Hubble observations.
