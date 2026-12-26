# NGC 1672 – a bar and a circumnuclear ring in eight Webb filters

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-1672-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-1672-webb-layers.zip) (326 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up, measured-only control, coverage masks, shifts, geometry and rendering settings.

The 7068 × 2693 RGB16 image uses eight public level 3 mosaics from JWST programme 2107, PHANGS. MIRI observed the galaxy on 8 February 2023 in F770W, F1000W, F1130W and F2100W. NIRCam followed on 9 February in F200W, F300M, F335M and F360M. The orientation follows [ESA/Webb weic2403k](https://esawebb.org/images/weic2403k/). Reference credit NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team. The published image supplied the framing and colour comparison only. This rendering also uses F200W to resolve stars.

The display grid samples 0.0315 arcsec per pixel, slightly coarser than the 0.03075 arcsec F200W mosaic. Longer NIRCam bands and MIRI retain their lower intrinsic resolution. A weighted sky projection uses each filter’s science and weight planes. Matching dust structure in F335M after continuum suppression and F770W gave median residuals of −0.18 and −0.14 pixels over 169 patches after translation. The F200W offset against F300M varied between the left and right sides. A one-pass correction used measured displacements at four columns, interpolating linearly between them. The median residual over 394 matched patches was +0.05 and +0.01 pixels. Individual sources can differ more, especially in the overlap.

The final crop trims 80 pixels from the left, 28 from the top, 52 from the right and 22 from the bottom to exclude poorly covered margins. White in the eight coverage masks indicates support. At 122 of 19,034,124 output positions at least one band lacks a measurement. The display master estimates those values only from neighbours within that band, using a three-pixel inpainting radius. The layers mark missing samples black and `measured-only.png` blacks out all 122 affected positions. Bright stellar centres in these areas remain uncertain.

The short infrared bands supply blue starlight and green highlights. The MIRI bands trace warm dust in orange and red. A smooth F200W and F300M continuum estimate reduces broad stellar light in the display mix, helping separate the ring from the nucleus. The layers use individual asinh stretches. Local contrast at two scales and highlight compression preserve bright knots. These are display colours and intensities with no photometric calibration of the composite.

Restore the eight files from the MAST product IDs in `webb/src-images/prefetch-provenance.json` and check `inputs-sha256.json`. Keep `shifts.json` and `render-settings.json` in `webb/out/`. The comparison uses `webb/src-images/official.jpg`. Run from the workshop.

```
python -I tools/prepare_phangs_week2.py --id 148 --force --shifts objects/ngc-1672/webb/out/shifts.json
python -I tools/phangs_detector_shift.py 148
python -I tools/render_phangs_relief.py --id 148 --settings objects/ngc-1672/webb/out/render-settings.json --export
```
