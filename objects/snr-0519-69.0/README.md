# SNR B0519−69.0

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [snr-0519-69.0-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.20.0/snr-0519-69.0-hubble-layers.zip) (22 MB). Each grayscale layer shows one stretched filter on the master image grid.

A red shell stands against the crowded stellar field of the Large Magellanic Cloud. The two-band view covers 192 × 90 arcseconds. The 3840 × 1800 master retains the ACS/WFC drizzled scale of 0.05 arcsec per pixel. North is 131.1° clockwise from up. The bright shell spans about 740 pixels, including its faint outer arcs.

## Hubble observations

The MAST FITS headers were checked on 24 December 2026. All four products identify E0519-69.0, programme 12017, PI John Hughes. The archive data total 1,711,457,280 bytes. See the [ACS filter tables](https://hst-docs.stsci.edu/acsihb/chapter-5-imaging/5-1-imaging-overview) for the bandpasses.

| UTC date | Combined product | Exposure | Display mapping |
|---|---|---:|---|
| 2010-04-17 | `hst_12017_01_acs_wfc_f550m_jbdq01_drc.fits` | 750 s | V continuum, cyan |
| 2011-04-21 | `hst_12017_02_acs_wfc_f550m_jbdq02_drc.fits` | 750 s | V continuum, cyan |
| 2010-04-17 | `hst_12017_01_acs_wfc_f658n_jbdq01_drc.fits` | 4757 s | Hα band, red |
| 2011-04-21 | `hst_12017_02_acs_wfc_f658n_jbdq02_drc.fits` | 4757 s | Hα band, red |

Only two filters are available for this reduction. The mapped colours show relative intensity. They cannot reconstruct full stellar colours or isolate individual lines within the F658N passband.

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_snr0519_laptop.py --layers
```

The script maps the four science and weight planes to a common orientation using WCS and measures residual offsets from the stellar field. It rejects sharp positive outliers inconsistent with the other visit and combines the images by weight. A small border is trimmed to avoid the uncovered detector corners. The two visits are about a year apart. Very fine moving structures may appear softer in the stack.

An inverse hyperbolic sine stretch lifts the faint shell. A soft highlight roll-off preserves more contrast between bright stars. The narrowband layer receives a small boost where the smoothed F658N signal exceeds the stretched continuum. Colour differences are smoothed over roughly one pixel. The individual 16-bit greyscale layers in `hubble/out/layers/` precede that last smoothing step. The 16-bit RGB review master and JPEG preview are in `hubble/out/`. The `--reuse` option reuses the saved stacks for display adjustments.

## Comparison

The [ESA/Hubble release potw1317a](https://esahubble.org/images/potw1317a/) shows a slightly wider 3995 × 1940 frame in the same orientation. The upper right double rim, lower curl and fine outer loops match the release. The first colour trial left a red cast over the star field. The second corrected the black levels and the third improved the contrast of extended emission. A final pass removed small cyan trails around isolated single-visit spikes by comparing their immediate surroundings with the other visit. Neither stack had an uncovered pixel in the final frame. The comparison image was used only for review.

The brightest star cores approach white and diffraction spikes remain visible. Inspect the paired filaments around (2150, 575), the lower rim around (2040, 1130) and the bright star below the shell at (2018, 1300), with positions measured from the top left. For 4K, show the full width or hold at up to 1.5×. Keep a 2× push brief. Motion is untested.

Data: Hubble, programme 12017 (PI John Hughes), from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Hubble & NASA. Acknowledgement: Claude Cornen.
