# NGC 248

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-248-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.29.0/ngc-248-hubble-layers.zip) (35 MB). Each grayscale layer shows one stretched filter on the master image grid.

Two bright clouds sit in a dense field of Small Magellanic Cloud stars. The Hubble ACS/WFC mosaic spans 133.35 arcseconds on a side. It measures 2667 × 2667 pixels at 0.05 arcsec per pixel, centred on RA 11.3449277°, Dec -73.3789569°. North lies 3.1° clockwise from up.

## Observations

Programme 13659, PI K. Sandstrom. The science headers and archive sizes were checked on 25 December 2026. The eight combined images total 1,938,648,960 bytes. The SHA-256 inventory identifies each input.

| MAST product | Date | Seconds |
|---|---|---:|
| `hst_13659_02_acs_wfc_f475w_jcnl02_drc.fits` | 2015-09-22 | 2067 |
| `hst_13659_02_acs_wfc_f550m_jcnl02_drc.fits` | 2015-09-22 | 742 |
| `hst_13659_02_acs_wfc_f658n_jcnl02_drc.fits` | 2015-09-22 | 1600 |
| `hst_13659_02_acs_wfc_f814w_jcnl02_drc.fits` | 2015-09-22 | 1860 |
| `hst_13659_07_acs_wfc_f475w_jcnl07_drc.fits` | 2015-09-27 | 2067 |
| `hst_13659_07_acs_wfc_f550m_jcnl07_drc.fits` | 2015-09-27 | 742 |
| `hst_13659_07_acs_wfc_f658n_jcnl07_drc.fits` | 2015-09-27 | 1600 |
| `hst_13659_07_acs_wfc_f814w_jcnl07_drc.fits` | 2015-09-27 | 1860 |

## Processing

Run from the workshop root with the isolated interpreter.

    ../.venv-composites/Scripts/python.exe -I tools/combine_ngc248_laptop.py --layers

Visit 02 (SMC-F18-WFC) contains the lower part of the reference field. Visit 07 (SMC-F11-WFC) adds the north. The script projects both visits with the FITS science and weight arrays. A phase correlation of F550M against the published frame sets a small translation. A fit to 1160 stars in F550M registers the two visits with median residual 0.069 pixel. The remaining filters are registered to F550M using stars from the corresponding visit. The registered visits overlap by 17.90–18.72% and together cover the whole frame. Local weighted estimates repair isolated detector holes in each band. A median offset corrects the difference in background in each pair. A cosine taper blends the overlap, with no transfer of data between filters.

F475W supplies blue, F550M green and F814W warm starlight. A narrow F658N excess after broadband continuum subtraction gives the pink hydrogen glow. Compact broadband peaks retain extra contrast within the nebula. Very bright peaks approach white. Neighbour comparisons suppress isolated detector events and the faintest signal receives stronger smoothing. A separate inverse hyperbolic sine stretch of each band supplies four grayscale16 display layers. The RGB16 image uses non-linear brightness, colour and local contrast adjustments. It is for display. Native crops and 4K stills were checked. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

[ESA/Hubble comparison](https://esahubble.org/images/heic1623a/) by NASA, ESA, STScI, K. Sandstrom (University of California, San Diego), and the SMIDGE team.
