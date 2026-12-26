# SNR 0548−70.4

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [snr-0548-70.4-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.32.0/snr-0548-70.4-hubble-layers.zip) (21 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

A pair of narrow arcs traces the upper left rim of the shell. Four short emission features cross the inner field. This 3260 × 3640 frame spans 129.16 × 144.22 arcsec at the native WFC3 sampling of 0.03962 arcsec per pixel. North lies 36.57° right of vertical.

## Observations

Hubble programme 13282, PI You-Hua Chu. The four public MAST WFC3/UVIS products total 2,049,361,920 bytes. File sizes, target, filters and science and weight geometries were verified. Hashes are in `hubble/src-images/week1-sha256.json`.

| Product | Date | Seconds | Display role |
|---|---|---:|---|
| `hst_13282_05_wfc3_uvis_f475w_icco05_drc.fits` | 2013-09-20 | 1070 | Blue and stellar brightness |
| `hst_13282_05_wfc3_uvis_f555w_icco05_drc.fits` | 2013-09-20 | 1190 | Green and stellar brightness |
| `hst_13282_05_wfc3_uvis_f656n_icco05_drc.fits` | 2013-09-20 | 1350 | Hydrogen emission in red and rose |
| `hst_13282_05_wfc3_uvis_f814w_icco05_drc.fits` | 2013-09-20 | 1131 | Red stellar colour |

## Reproduction

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_snr0548_laptop.py --layers
```

The script projects weighted science arrays onto a common grid, then trims the shallow edges. Registration against F475W was checked using hundreds of stars. Local medians estimate the sky under the broadband stars and reduce the effect of a ring-like reflection in the lower left. Stellar brightness combines F475W, F555W and F814W in proportions of 42%, 38% and 20%. Smoothed ratios give cooler and warmer stars different colours. The F814W contribution to hue increases with stellar brightness. Sparse low-weight samples were interpolated from same-band neighbours, affecting fewer than 0.001% of each layer.

For F656N the code masks bright continuum sources, estimates a smooth background separately on the two detector chips and subtracts a small stellar contribution. Weighted smoothing uses finer scales where the measured contrast permits. An arcsinh stretch and highlight compression bring out the shell. The faintest parts of the rim remain discontinuous and weak stellar residuals can resemble knots. The display is unsuitable for quantitative line measurements.

The directory `hubble/out/` contains a 16-bit RGB PNG, JPEG preview, four stretched 16-bit grayscale layers and four masks. White mask pixels mark usable measured coverage and black marks excluded or interpolated pixels. The masks describe the input footprints before suppression of stars in the hydrogen display.

## Review

The [Hubble Hα panel from Li et al. (2021)](https://doi.org/10.3847/1538-4357/ac2c04) is a single-band, inverted grayscale comparison. Its 3 × 3 arcmin field has north up. The bright star just outside the rim, doubled filaments, interior structures and gap in the shell align after rotating the composite back to north. The comparison in `hubble/out/north.jpg` places the rotated preview on the left and the published Hα crop on the right. The colour scheme is independent. No published pixels entered the processing.

At 4K the wide view keeps the complete rim. A slow move from the upper left filaments near (640, 1150) to the inner features near (1870, 1700) works at 1.5×. At 2× the line emission looks soft and noise is visible. Coordinates start at upper left. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — C.-J. Li, Y.-H. Chu, J. C. Raymond, B. Leibundgut, I. R. Seitenzahl and G. Morlino, 2021, ApJ 923, 141, [Figure 1](https://content.cld.iop.org/journals/0004-637X/923/2/141/revision1/apjac2c04f1_hr.jpg), lower right panel cropped for comparison.
