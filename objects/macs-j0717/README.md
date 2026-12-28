# MACS J0717.5+3745

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j0717-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.72.0/macs-j0717-hubble-layers.zip) (76 MB). 7 grayscale layers, 14 masks, measured-only control, source checksums and processing notes.

DS-382 · Hubble ACS/WFC and WFC3/IR · 2130 × 2430 px · 16-bit RGB PNG · 0.05 arcsec per pixel

The common 106.5 × 121.5 arcsec field retains the central galaxies and arcs. North lies 56.4° right of vertical. This reconstruction uses one visit per filter from the Frontier Fields programme GO-13498, PI Jennifer Lotz. The [published heic1523b comparison](https://esahubble.org/images/heic1523b/) draws on deeper coverage. Its matched crop uses 910 registered features. Credit NASA, ESA and the HST Frontier Fields team (STScI).

| Filter | Visit | Date | Seconds |
|---|---|---|---:|
| F435W | B3 | 2 October 2014 | 5080 |
| F606W | 02 | 11 November 2014 | 5046 |
| F814W | 01 | 18 October 2013 | 5246 |
| F105W | 98 | 22 March 2015 | 5511.75 |
| F125W | 65 | 24 March 2015 | 5511.75 |
| F140W | 45 | 5 March 2015 | 5511.75 |
| F160W | 94 | 18 March 2015 | 5611.75 |

All seven filters support every pixel of the final crop. The IR frames retain their coarser native sampling of about 0.128 arcsec per pixel after registration onto the ACS grid. Residual fits to F814W used 581 to 1179 matched features per band and had median residuals below 0.41 output pixel. The crop excludes the outer IR margins and two low-weight regions at left.

The blue channel emphasises F435W and F606W, green combines the optical and infrared measurements, and red emphasises the four infrared bands. The display suppresses isolated single-filter excursions and applies adaptive smoothing to low-contrast areas. Blue and infrared intensity ratios help distinguish the cool and warm colours. Small, faint features can be affected by smoothing, noise and residual registration differences. Bright stars retain diffraction spikes and chromatic fringes.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_375_382_408.py 382 --stage --force --prepare --level --render --export
