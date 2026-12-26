# NGC 4321 (Messier 100) – a spiral arm and nucleus in eight Webb filters

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-4321-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-4321-webb-layers.zip) (249 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up, measured-only control, coverage masks, shifts, geometry and rendering settings.

The 3352 × 4152 RGB16 image uses eight public level 3 mosaics from JWST programme 2107, PHANGS. NIRCam and MIRI observed NGC 4321 on 17 January 2023. The 105.6 × 130.8 arcsec field follows [ESA/Webb weic2403q](https://esawebb.org/images/weic2403q/) with the nucleus near the right edge. This view covers part of the galaxy. Reference credit NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team. The published image provided framing and a visual comparison only.

The grid samples 0.0315 arcsec per pixel, slightly coarser than the 0.03075 arcsec F200W mosaic. Longer NIRCam bands and MIRI retain their lower intrinsic resolution. A weighted sky projection uses each filter’s science and weight planes. Small translations from stellar centroids and matching structure bring the eight mosaics into register. Against F300M, median F200W, F335M and F360M residuals were within 0.02 pixels in both axes across 285 patches. The comparison between continuum-suppressed F335M and F770W gave median offsets of +0.05 and −0.40 pixels across 143 patches. Individual features vary with wavelength.

White in the eight coverage masks indicates support. At 111 of 13,917,504 positions at least one NIRCam measurement is missing. MIRI covers the complete frame. For display, the master estimates missing values from neighbours in the same band using a three-pixel inpainting radius. The layers mark missing samples black, and `measured-only.png` blacks out all 111 affected positions. Bright stellar centres there remain uncertain.

F200W, F300M, F335M and F360M contribute blue and cyan light. F770W, F1000W, F1130W and F2100W emphasize warm dust. A smooth F200W and F300M continuum estimate reduces broad stellar light in the display mix and separates dust lanes in the central ring. Individual asinh stretches, local contrast at two scales and highlight compression bring out compact knots along the arms. The colours and brightness are for display. Photometry requires the calibrated mosaics.

Restore the eight files from the MAST product IDs in `webb/src-images/prefetch-provenance.json` and check `inputs-sha256.json`. Keep `shifts.json` and `render-settings.json` in `webb/out/`. The comparison uses `webb/src-images/official.jpg`. Run from the workshop.

```
python -I tools/prepare_phangs_week2.py --id 182 --force --shifts objects/ngc-4321/webb/out/shifts.json
python -I tools/render_phangs_relief.py --id 182 --settings objects/ngc-4321/webb/out/render-settings.json --export
```
