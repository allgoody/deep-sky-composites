# DEM L249

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `dem-l249-hubble-layers.zip` (82 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Two red ridges trace the lower edge of this supernova remnant in the Large Magellanic Cloud. The field spans about 2.51 × 2.62 arcminutes. The image is 3800 × 3960 pixels at 0.03963 arcseconds per pixel. North points 70.50 degrees left of vertical.

## Hubble observations

The four calibrated MAST products use WFC3/UVIS programme 13282, visit 07, PI You-Hua Chu. Programme, dates, exposure times and pivot wavelengths were checked in their FITS headers on 18 December 2026. Filter descriptions follow the metadata in [Aftermath of a Cosmic Cataclysm](https://esahubble.org/images/potw2219a/).

| MAST product | February 2014 | Seconds | Pivot nm | Signal | Display RGB × level |
| --- | --- | ---: | ---: | --- | --- |
| hst_13282_07_wfc3_uvis_f475w_icco07_drc.fits | 17 | 1070 | 477.3 | g, blue starlight and emission | blue (0.035, 0.16, 1) × 1.14 |
| hst_13282_07_wfc3_uvis_f555w_icco07_drc.fits | 18 | 1190 | 530.8 | V, visible starlight and emission | green (0.15, 1, 0.21) × 0.94 |
| hst_13282_07_wfc3_uvis_f656n_icco07_drc.fits | 18 | 1350 | 656.1 | Hydrogen H-alpha | red-orange (1, 0.155, 0.044) × 1.05 |
| hst_13282_07_wfc3_uvis_f814w_icco07_drc.fits | 18 | 1131 | 803.4 | I, red and near-infrared starlight | deep red (1, 0.11, 0.08) × 0.91 |

## Processing

Place the four FITS products and the published JPEG named `potw2219a-published.jpg` in `objects/dem-l249/hubble/src-images/`. Run `python -I tools/combine_dem_l249.py --layers` from the workshop root. Add `--reuse` only for stretch and colour adjustments after registration and cleaning.

The output `hubble/out/hubble-4-filters.png` uses the press image for framing and comparison only. Its coordinates and 3,741 matched stars define a common transformation from the shared FITS grid. The four science planes supply all image values. Weight maps guide resampling. About 0.014% of pixels per filter had very low weight and were interpolated from neighbouring measurements in the same band. A cross-filter check rejects isolated sharp outliers. F555W and F814W estimate the stellar continuum in F656N. Separate smoothing scales preserve sharp stars and dense knots while suppressing noise in faint gas. A mild local contrast boost and soft highlight compression follow the filter sum.

The four 16-bit display layers, quarter-size blur maps and JSON recipe in `hubble/out/layers/` reconstruct the master within one 8-bit level. For quantitative work use the archive data.

## Comparison and limits

The left side of `comparison.jpg` and `detail.jpg` shows our image. The right side shows ESA/Hubble & NASA, Y. Chu, potw2219a. The double lower arc, bright fork, broader upper clouds and bright stars coincide. Our sky is darker and the gas is smoother. The lower arc shows less blue than the release. Residual mottling and small dark depressions remain around some stars in the hydrogen channel. Bright stars show diffraction spikes and faint coloured fringes. The lower-weight detector crossing near the middle did not produce an obvious seam in the stills.

Start with `whole-4k.png` at 0.55×, then follow the red ridge from (620, 2650) through (1370, 3180) to (2970, 2690), measured from the top left. The bright star near (2985, 1400) anchors the upper field. `arc-4k.png` enlarges a 2560 × 1440 crop starting at (720, 2130). Hold at native size for detail. Use 1.5× briefly because gas softness and mottling become visible. Only stills were tested.

Data: Hubble, programme 13282 (PI You-Hua Chu), from MAST/STScI. Processing: Mind Margins.
