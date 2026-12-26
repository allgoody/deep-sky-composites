# UKIDSS Ultra Deep Survey field · CANDELS tile

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ukidss-ultra-deep-survey-field-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.52.0/ukidss-ultra-deep-survey-field-hubble-layers.zip) (20 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks, detail and measured-only control.

This Hubble image covers a single 84 × 84 arcsecond section of the CANDELS UDS field centred at RA 34.407135°, Dec −5.18280278° (ICRS). North is up and east is left. The 1,680 × 1,680 px RGB16 master samples the ACS grid at 0.05 arcsec per pixel. The infrared measurements are coarser. Many faint sources seen in the wider and deeper published mosaic are barely visible in this shorter integration.

## Archive inputs

[CANDELS UDS](https://archive.stsci.edu/hlsp/candels/uds-images) · NASA/ESA Hubble programme 12064, PI S. Faber. All four calibrated visit products are from [MAST](https://mast.stsci.edu/).

| Camera and visit | Filter | UTC date | Integration | Retained coverage |
| --- | --- | --- | ---: | ---: |
| ACS/WFC 5M | F606W | 2010-12-29 | 692 s | 99.31% |
| ACS/WFC 5M | F814W | 2010-12-29 | 1,239 s | 96.86% |
| WFC3/IR 2L | F125W | 2011-01-01 | 955.87 s | 100% |
| WFC3/IR 2L | F160W | 2011-01-01 | 1,805.87 s | 100% |

## Reading the image

The composite uses sky-subtracted, photometrically scaled count rates. The pipeline projects each SCI and weight plane to the same grid, then refines the WCS alignment against F160W using compact sources. Median inlier residuals are 0.46, 0.58 and 0.29 pixels for F606W, F814W and F125W. Strong isolated optical excursions along the detector join were screened against independent optical and infrared data. F606W carries most of the blue, F814W contributes green, and the two infrared filters dominate red. A nonlinear stretch, signal-dependent smoothing and local contrast preserve the bright centres against a dark background. This is a display image. Colour and faint-source structure near the detector gap are less reliable.

Both IR filters support every pixel. The master uses the available bands in areas of partial coverage. Where optical measurements are missing, colour is estimated from supported bands, with a soft transition near mask edges. White in each 1,680 × 1,680 px mask indicates retained support. The matching 16-bit grayscale layers have zero outside their masks. The 1,680 × 1,680 px all-band control blacks out 104,265 positions missing one or more bands. Four filters contribute at 96.31% of positions, three at 100,268 positions and two at 3,997 positions. The native detail is 820 × 820 px.

## Reference and reproducibility

[NASA/ESA Hubble 2011-31e](https://science.nasa.gov/asset/hubble/candels-ultra-deep-survey-uds/) · NASA, ESA, A. van der Wel (Max Planck Institute for Astronomy, Heidelberg, Germany), H. Ferguson and A. Koekemoer (STScI), and the CANDELS team. The 1,400 × 1,400 px comparison crop starts near x=4060, y=2472 in the 15,516 × 8,255 px release. The 1,552 × 826 px locator marks its position. Matching the F160W field against a quarter-scale reference gave normalized correlation 0.827. Reference imagery is for comparison only.

With the verified inputs in the lab, run the following using the workshop environment. Frame identifiers and hashes are preserved in the provenance and input ledgers.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_246_252.py 252 --align
& ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_246_252.py 252 --export
```
