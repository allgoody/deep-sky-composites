# Eastern Veil Nebula, south-east cloud

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `veil-east-hubble-layers.zip` (66 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The curved blue front crosses a red-orange filament in the south-east of the Cygnus Loop. The master `eastern-veil.png` is 4,000 x 3,928 pixels at about 0.0397 arcsec per pixel, covering 2.64 x 2.60 arcminutes. North points 1.34 degrees right of straight up.

## Observations

Hubble WFC3/UVIS programme 17462, PI Ravi Sankrit, visit 52, 20 June 2024. The three drizzled MAST products total 701.5 MB. Observation details come from the cached FITS headers checked on 17 December 2026. There was no live archive query or new download. The F502N frame from visit 01 is blurred and visit 51 shows numerous streaks and isolated hits. Visit 52 alone gives full coverage in every band.

| Filter | Pivot (nm) | Exposure (s) | Signal | Display RGB | Level |
| --- | ---: | ---: | --- | --- | ---: |
| F502N | 501.0 | 2944 | [O III] | Blue (0.08, 0.56, 1) | 1.02 |
| F656N | 656.1 | 2408 | H-alpha | Amber (1, 0.545, 0.018) | 0.48 |
| F673N | 676.6 | 2408 | [S II] | Red (1, 0.024, 0.018) | 0.68 |

- `hst_17462_52_wfc3_uvis_f502n_if7n52_drc.fits`
- `hst_17462_52_wfc3_uvis_f656n_if7n52_drc.fits`
- `hst_17462_52_wfc3_uvis_f673n_if7n52_drc.fits`

## Processing

Run these commands from the workshop root with the three FITS products and the comparison image in `objects/veil-east/hubble/src-images/`.

```
python -I tools/combine_veil_east.py --layers
python -I tools/experiment_veil.py --layers
python -I tools/veil_contrast.py
```

The final output is in `hubble/out/contrast/`. We align the exposures using stars, reject isolated detector hits and smooth faint emission more than bright edges. A shared compact-source signal keeps stars close to white. A gentle brightness curve deepens the sky between filaments and lifts the ridges. The three 16-bit display layers include that curve and the compact-source signal. Use the FITS files for photometry.

## Reference and limits

[Lifting the veil](https://esahubble.org/images/potw2508a/) by ESA/Hubble & NASA, R. Sankrit supplied the framing and visual reference only. The lower arcs show less colour separation here. Faint gas looks softer, with some mottling and noise near the detector seam. Bright stellar cores saturate and some show coloured halos.

## Credit

NASA/ESA Hubble Space Telescope, programme 17462 (PI Ravi Sankrit), via MAST/STScI. Processing by Mind Margins.
