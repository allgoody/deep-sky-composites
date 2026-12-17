# Western Veil Nebula (NGC 6960)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `veil-west-hubble-layers.zip` (285 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

A six-pointing view of filaments in the western part of the Cygnus Loop. **Master** — `hubble-5-filters-mosaic.png`, 10,400 × 6,800 pixels. The scale is about 0.040 arcsec per pixel, covering 6.93 × 4.53 arcminutes. North points toward the lower left, about 42.3 degrees left of straight down.

## Hubble observations

WFC3/UVIS programme 14056, PI Zolt Levay. Visits 01 through 06 span 14–18 April 2015. The 30 combined MAST products occupy 13.42 GB. Their FITS headers were checked on 17 December 2026 against the cached archive inventory. The exposure totals below sum EXPTIME across all six fields, so they differ slightly from the survey totals. No live MAST query was made.

| Filter | Approx. pivot (nm) | Exposure (s) | Signal | Display RGB | Level |
| --- | ---: | ---: | --- | --- | ---: |
| F502N | 501 | 17,100 | [O III] | Blue (0.035, 0.52, 1) | 1.00 |
| F555W | 531 | 1,080 | Visible starlight | Green (0.16, 1, 0.65) | 0.35 |
| F657N | 657 | 7,200 | H-alpha and [N II] | Amber (1, 0.74, 0.08) | 0.80 |
| F673N | 677 | 11,970 | [S II] | Red (1, 0.08, 0.015) | 0.46 |
| F814W | 803 | 720 | Near-infrared starlight | Deep red (1, 0.06, 0.02) | 0.24 |

### Product names

- `hst_14056_01_wfc3_uvis_f502n_icsv01_drc.fits`
- `hst_14056_01_wfc3_uvis_f555w_icsv01_drc.fits`
- `hst_14056_01_wfc3_uvis_f657n_icsv01_drc.fits`
- `hst_14056_01_wfc3_uvis_f673n_icsv01_drc.fits`
- `hst_14056_01_wfc3_uvis_f814w_icsv01_drc.fits`
- `hst_14056_02_wfc3_uvis_f502n_icsv02_drc.fits`
- `hst_14056_02_wfc3_uvis_f555w_icsv02_drc.fits`
- `hst_14056_02_wfc3_uvis_f657n_icsv02_drc.fits`
- `hst_14056_02_wfc3_uvis_f673n_icsv02_drc.fits`
- `hst_14056_02_wfc3_uvis_f814w_icsv02_drc.fits`
- `hst_14056_03_wfc3_uvis_f502n_icsv03_drc.fits`
- `hst_14056_03_wfc3_uvis_f555w_icsv03_drc.fits`
- `hst_14056_03_wfc3_uvis_f657n_icsv03_drc.fits`
- `hst_14056_03_wfc3_uvis_f673n_icsv03_drc.fits`
- `hst_14056_03_wfc3_uvis_f814w_icsv03_drc.fits`
- `hst_14056_04_wfc3_uvis_f502n_icsv04_drc.fits`
- `hst_14056_04_wfc3_uvis_f555w_icsv04_drc.fits`
- `hst_14056_04_wfc3_uvis_f657n_icsv04_drc.fits`
- `hst_14056_04_wfc3_uvis_f673n_icsv04_drc.fits`
- `hst_14056_04_wfc3_uvis_f814w_icsv04_drc.fits`
- `hst_14056_05_wfc3_uvis_f502n_icsv05_drc.fits`
- `hst_14056_05_wfc3_uvis_f555w_icsv05_drc.fits`
- `hst_14056_05_wfc3_uvis_f657n_icsv05_drc.fits`
- `hst_14056_05_wfc3_uvis_f673n_icsv05_drc.fits`
- `hst_14056_05_wfc3_uvis_f814w_icsv05_drc.fits`
- `hst_14056_06_wfc3_uvis_f502n_icsv06_drc.fits`
- `hst_14056_06_wfc3_uvis_f555w_icsv06_drc.fits`
- `hst_14056_06_wfc3_uvis_f657n_icsv06_drc.fits`
- `hst_14056_06_wfc3_uvis_f673n_icsv06_drc.fits`
- `hst_14056_06_wfc3_uvis_f814w_icsv06_drc.fits`

## Rebuild

Run from the workshop root, with the FITS files and `heic1520a-published.jpg` under `objects/veil-west/hubble/src-images/`.

```powershell
python -I tools/combine_veil_west.py --layers
```

Add `--reuse` to reuse all five cached mosaics. The optional `tools/register_veil_west.py` reproduces the initial coarse alignment using the blue channel of the reference. The main script refines it against stars on the native F502N grid with 39–62 matches per visit. All five filters in a visit have the same WCS. The reference supplies coordinates only. The output excludes a narrow border of the reference.

Each visit contributes in proportion to its weight map, with a 220-pixel taper near the edges. The median difference against overlapping visits sets a constant offset per tile per filter. All five bands cover the entire crop. The script suppresses sharp outliers confined to a single band and smooths diffuse low-signal gas. Short wide-band exposures contribute compact sources. For stars detected in both wide filters, the visible continuum above the background supplies a common stellar signal in the three narrow bands to reduce red halos. Each plane gets an asinh stretch. Local contrast, saturation and highlight rolloff follow the weighted sum.

`hubble/out/layers/` contains five 16-bit grayscale layers, five reduced blur maps and reconstruction settings in JSON. The wide layers show stellar light, and stellar cores in the narrow layers are balanced for display. These are display assets, unsuitable for flux measurements.

## Review and framing

The comparison uses [Revisiting the Veil Nebula, heic1520a](https://esahubble.org/images/heic1520a/). Credit for the reference image: NASA, ESA, Hubble Heritage Team. The left panels of `hubble/out/compare.jpg` and `hubble/out/crops.jpg` are our composite. The right panels show the reference at matching scales.

The interleaved ridges and curved arcs line up. Our gas has a blue and amber palette, with deeper black and less visible faint haze. The reference shows more pink and green. The first run turned too many stars red. Balancing the compact stellar signal in the second run improved this, though the brightest stars still have warm halos, saturated cores and diffraction spikes. At native scale a few red and blue specks remain near (3760, 3150) and the subdued gas can look mottled. No prominent pointing boundary appeared in the inspected 4K samples.

The 3840 × 2160 checks in `hubble/out/` show the complete field at 3304 × 2160 with side margins (`whole-4k.png`) and a 2560 × 1440 source crop beginning at (2300, 3140) enlarged 1.5 times (`push-4k.png`). The upper row of `checks.jpg` samples the whole frame and the lower row samples the zoom. Follow the leading ridge from (3130, 4370) to (5130, 3010) and then (7550, 2300), measured from the top left. Prefer one screen pixel per master pixel or less for a long hold. At 1.5 the filaments become soft and grain is more obvious. Use that limit only briefly. These checks cover stills only.

## Credit

Data: Hubble, programme 14056 (PI Zolt Levay), from MAST/STScI. Processing: Mind Margins.
