# SNR 0454-67.2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [snr-0454-67.2-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.18.0/snr-0454-67.2-hubble-layers.zip) (68 MB). Each grayscale layer shows one stretched filter on the master image grid.

Red and blue-green filaments cross a crowded star field in the Large Magellanic Cloud. The brightest continuous arc runs through the lower half. At 3858 x 3989 pixels, the master spans 2.55 x 2.63 arcminutes at 0.03962 arcseconds per pixel. A 3840 x 2160 frame can follow the filaments vertically at native sampling.

## Hubble observations

The MAST/STScI science mosaics come from Hubble WFC3/UVIS programme 13282 (PI You-Hua Chu), visit 09 on 15 October 2014. Checked the headers and archive on 20 December 2026. Each filename follows `hst_13282_09_wfc3_uvis_<filter>_icco09_drc.fits` with the filter in lowercase.

| Filter | Integration (seconds) | Display contribution |
| --- | ---: | --- |
| F475W | 1070 | Blue |
| F555W | 1137 | Green |
| F656N | 1350 | Hydrogen alpha, predominantly red |
| F814W | 1070 | Red |

## Processing and comparison

Run `python -I tools/combine_snr_0454_67_2.py` from the workshop root with Astropy, NumPy and OpenCV. Place the science files in `objects/snr-0454-67.2/hubble/src-images/`. WCS registration places all four bands at the orientation of the [ESA/Hubble comparison potw1848a](https://esahubble.org/images/potw1848a/). The comparison crop excludes 69 pixels at left, 18 at right, 81 at top and 95 at bottom to limit edge noise and avoid unexposed corners.

The script uses exposure weights and local interpolation inside each filter at isolated missing samples. It softens faint broadband noise, suppresses sharp single-band outliers and smooths hydrogen emission before separate inverse hyperbolic sine stretches. Bright stars receive less hydrogen contribution, preserving their broadband colours. Some grain remains in the faintest emission and a few bright stars have coloured spikes. The four registered 16-bit greyscale layers are stretched for display.

Data from the NASA/ESA Hubble Space Telescope, via MAST/STScI. Processing by Mind Margins.
