# NGC 1300, barred spiral galaxy

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [ngc-1300-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/ngc-1300-hubble-layers.zip) (112 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Two Hubble ACS/WFC pointings cover the bar, the bright inner spiral and the dust lanes extending into the outer arms. The master `hubble-4-filters-mosaic.png` is 6600 × 3720 pixels, about 5.5 × 3.1 arcminutes at 0.05 arcsec per pixel. North points 29.9 degrees to the right of vertical. East points towards the upper left.

## Data

MAST TAP and the calibrated FITS headers were checked on 18 December 2026. All eight HAP-SVM products are public exposures from Hubble programme 10342 (PI Keith Noll). The images are in electrons per second. The table gives the exposure at each pointing and the pivot wavelength from PHOTPLAM.

| Filter | Pivot nm | Seconds per pointing | Signal | Display RGB | Level |
| --- | ---: | ---: | --- | --- | ---: |
| F435W | 432.92 | 2720 | Blue starlight | (0.035, 0.122, 1) | 0.995 |
| F555W | 536.02 | 1360 | Visible starlight | (0.135, 0.93, 0.092) | 0.899 |
| F658N | 658.40 | 2720 | H-alpha and possible nitrogen emission after continuum subtraction | (1, 0.07, 0.092) | 0.388 |
| F814W | 804.75 | 1360 | Near-infrared starlight | (1, 0.135, 0.022) | 1.003 |

| Target | Date in September 2004 | MAST files |
| --- | --- | --- |
| NGC1300-POS1 | 21 | `hst_10342_01_acs_wfc_f435w_j93s01_drc.fits`, `hst_10342_01_acs_wfc_f555w_j93s01_drc.fits` |
| NGC1300-POS1 | 26 | `hst_10342_02_acs_wfc_f658n_j93s02_drc.fits`, `hst_10342_02_acs_wfc_f814w_j93s02_drc.fits` |
| NGC1300-POS2 | 23 | `hst_10342_03_acs_wfc_f435w_j93s03_drc.fits`, `hst_10342_03_acs_wfc_f555w_j93s03_drc.fits` |
| NGC1300-POS2 | 22 | `hst_10342_04_acs_wfc_f658n_j93s04_drc.fits`, `hst_10342_04_acs_wfc_f814w_j93s04_drc.fits` |

## Build

Run from the workshop root.

```
python -I tools/fetch_ngc1300.py
python -I tools/combine_ngc1300.py --layers
```

The downloader checks FITS structure and file sizes. Add `--reuse` to the combine command to read the registered mosaics after the first run. The master, comparisons, checks and four 16-bit display layers with their blur maps and JSON settings are in `objects/ngc-1300/hubble/out/` and its `layers/` subfolder.

We use the sky coordinates and compact sources in the comparison JPEG for registration. All image values come from the FITS science planes. Each band is placed on the common grid, with a constant sky adjustment measured in the overlap and a weighted blend near the tile edges. A small crop removes incomplete coverage along the bottom left. Isolated holes use neighbours in the same band. We convert the count rates using PHOTFLAM, reject isolated single-filter spikes and apply stronger smoothing where signal is faint. We estimate the continuum in the narrow filter from F555W and F814W. A common brightness correction preserves structure in the luminous nucleus. The broad bands are attenuated slightly where strong line emission would otherwise turn white. The emission layer is a display estimate, unsuitable for photometry.

## Review and limits

The reference is [ESA/Hubble opo0501a](https://esahubble.org/images/opo0501a/), released on 11 January 2005, credited to NASA, ESA, and The Hubble Heritage Team (STScI/AURA). It uses the same four ACS filters.


Median registration residuals against the press image are 0.17–0.21 pixel in the broad bands and 0.43–0.44 pixel in F658N. The final crop contains 10 invalid F435W samples, 6 in F555W, none in F658N and 31 in F814W. The largest connected group is 17 pixels. Each missing value uses only valid pixels in the surrounding 7 × 7 window of its own filter.

At full size the bar looks warmer than the Hubble Heritage version, with more pronounced dust lanes and a brighter central spiral. The very centre and brightest foreground stars tend to white. The pink knots stand out more strongly in the arm on the right. Faint outer regions show grain and some residual coloured specks. Low exposure along the two detector gaps can leave local noise. No continuous gap or tile seam stood out in the 4K checks. The four saved layers and their blur maps reproduce the master with zero differing RGB samples.

## Camera moves

Coordinates start at the upper left of the cropped master. Open on the whole galaxy, follow the bar from the left-hand dust lane (1830, 1350) to the central spiral (3240, 1750), then pan to the active arm (4850, 1690). The faint outer arm at (3830, 3350) works best wide.

For 3840 × 2160 delivery, a 3840-pixel-wide source crop keeps native detail, about 1.72× the whole view. Reserve a 2560-pixel-wide crop (2.58× the whole view) for a brief move on the bright arm. At that limit the grain is visible and the stars soften. The three static checks are `whole-4k.png`, `native-4k.png` and `push-4k.png`. Motion has yet to be tested.

## Credit

Data: Hubble, programme 10342 (PI Keith Noll), from MAST/STScI. Processing: Mind Margins.
