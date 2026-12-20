# Monkey Head Nebula - NGC 2174

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [monkey-head-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.15.0/monkey-head-hubble-layers.zip) (13 MB). Each grayscale layer shows one stretched filter on the master image grid.

Backlit dust pillars in the infrared, observed with Hubble WFC3/IR in four pointings. The image measures 1840 x 1780 pixels at approximately 0.12825 arcsec per pixel. North points about 145 degrees right of vertical.

| Band | Signal | Display colour |
| --- | --- | --- |
| F105W | Near-infrared Y band | Blue |
| F125W | Near-infrared J band | Green |
| F160W | Near-infrared H band | Red |

Run `python -I tools/combine_monkey_head.py --layers` from the workshop root. Visits 03, 04 and 51 supply three combined fields. The fourth uses a separately drizzled science product in each filter from visit 52. This avoids severe double images and rectangular stellar residuals in the combined visit 52 products. Visits 01 and 02 showed severe artefacts and were excluded.

Registration starts with the sky coordinates in the FITS headers. Small rotation, scale and position corrections use stellar centres matched to the published frame. No reference pixels were copied. Relative sky offsets come from the median differences in each overlap. The mosaic favours the upper pointings at detector blemishes in the lower tiles. The crop excludes detector edges, with one or two isolated uncovered pixels per band interpolated from surrounding measurements. Isolated particle hits and dropouts are suppressed before asinh stretching and local contrast enhancement.

Compared against [ESA/Hubble heic1406a](https://esahubble.org/images/heic1406a/). The main pillar and illuminated rim follow the published image. The shadows are warmer and the field is slightly tighter. A few faint specks, softened stars and small background variations remain, particularly in the lower right where there is only one science image per filter. The brighter stars have saturated cores. Follow the pillar tip (875, 742) toward the illuminated wall (1210, 535). Keep a held view below 1.4 screen pixels per image pixel and a short push below 1.7.

Data: NASA/ESA Hubble Space Telescope, programme 13623 (PI Zolt Levay), from MAST/STScI. Processing: Mind Margins.

## Display layers and observations

Each grayscale 16-bit PNG uses the master grid. To recover the stretched channel before mixing, divide by 65535 and multiply by 5. The final image uses a soft highlight rolloff. These display layers are unsuitable for photometry. Coordinates above are measured from the upper left.

Archive headers checked 20 December 2026.

| Date (UTC) | Product | Exposure |
| --- | --- | ---: |
| 2014-02-08 | `hst_13623_03_wfc3_ir_f105w_ichx03_drz.fits` | 2205.87 s |
| 2014-02-08 | `hst_13623_03_wfc3_ir_f125w_ichx03_drz.fits` | 1805.87 s |
| 2014-02-08 | `hst_13623_03_wfc3_ir_f160w_ichx03_drz.fits` | 1605.87 s |
| 2014-02-11 | `hst_13623_04_wfc3_ir_f105w_ichx04_drz.fits` | 2205.87 s |
| 2014-02-11 | `hst_13623_04_wfc3_ir_f125w_ichx04_drz.fits` | 1805.87 s |
| 2014-02-11 | `hst_13623_04_wfc3_ir_f160w_ichx04_drz.fits` | 1605.87 s |
| 2014-02-24 | `hst_13623_51_wfc3_ir_f105w_ichx51_drz.fits` | 2205.87 s |
| 2014-02-24 | `hst_13623_51_wfc3_ir_f125w_ichx51_drz.fits` | 1805.87 s |
| 2014-02-24 | `hst_13623_51_wfc3_ir_f160w_ichx51_drz.fits` | 1605.87 s |
| 2014-02-24 | `hst_13623_52_wfc3_ir_f105w_ichx52ch_drz.fits` | 1102.94 s |
| 2014-02-24 | `hst_13623_52_wfc3_ir_f125w_ichx52cc_drz.fits` | 902.94 s |
| 2014-02-24 | `hst_13623_52_wfc3_ir_f160w_ichx52cf_drz.fits` | 802.93 s |
