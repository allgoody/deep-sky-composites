# NGC 1514 (Crystal Ball Nebula) — partial coverage

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `ngc-1514-webb-layers.zip` (16 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Coverage warning.** All three Webb filters lack data across part of the right-hand ring. The dark gap marks missing observations and does not indicate a break in the gas. We left this area unfilled. Use the central crop for a layer demonstration. For a view of both complete rings use the [ESA/Webb reference](https://esawebb.org/images/weic2508a/) with the appropriate credit.

## Data

Webb MIRI, programme 1238, PI Michael E. Ressler. Observed 2023-09-27. The cached MAST survey (research/data/pn/ngc1514.json, 2026-11-26) lists the science products as PUBLIC. FITS headers, footprints and the embedded ESA/Webb reference metadata checked 2026-12-17. All 36 files were cached (1.10 GB). The mosaic uses 33, including overlapping fields labelled Background-1-SSW and Background-2-SW. The separate o001_t001 sky field does not cover the nebula.

Product names follow `jw01238-{visit}_miri_{filter}_i2d.fits`. Use lowercase filter identifiers and these visit strings for each band.

```
o011_t017 o012_t019 o013_t011 o014_t012 o015_t013 o016_t018
o017_t014 o018_t021 o019_t015 o020_t016 o021_t022
```

| Filter | Measured light | Display RGB | Level |
|---|---|---|---|
| F770W | 7.7 micron mid-infrared, including the PAH band | blue (0.11, 0.36, 1) | 1.05 |
| F1280W | 12.8 micron mid-infrared | yellow-green (0.75, 0.97, 0.12) | 0.87 |
| F2550W | 25.5 micron mid-infrared | red (1, 0.09, 0.04) | 0.85 |

Each filter measures a band of light. The colours do not identify individual species.

## Build and review

Run from the lab root. Add `--reuse` to reuse the matched mosaics.

```
python -I tools/combine_ngc1514.py --layers
```

The master is `webb-miri-3-filters.png`, 2315 x 2278 at 0.111 arcsec/pixel, north 8.16 degrees left of up, east left. Frame adjusted from the reference metadata using stars. The cropped field spans roughly 4.28 by 4.21 arcminutes. The script reprojects by locally linear WCS, measures median differences in overlaps, solves tile offsets, then estimates a repeating detector background from overlap residuals. A sky plane fitted beyond 1030 pixels from centre removes the remaining gradient. Small interior defects are interpolated within each band. Six missing F770W core pixels use their bright rim. The outer footprint fades over 120 pixels. No other filter or press-image pixels fill missing sky.

The 16-bit layers, reduced blurs and mixing instructions are in `webb/out/layers/`. In `compare-full.png` and `compare.jpg` our image is left and weic2508a is right. In `crops.png` each pair follows the same order. `whole-4k.png` and `centre-4k.png` are Lanczos still checks.

The paired arcs, crossing filament and pink central shell match the reference where covered. The white central star is brighter and its spikes are stronger. The brightest ridges lose some fine contrast. Faint residual colour differences and steps remain in the outer sky and near the lower-right join. The right edge has no samples in any band at x=2010–2049, y=1000–1199. The press image shows the arc continuing there. The gap is visible even in the reduced whole-object view. Keep the coverage warning with any reproduction of the full frame.

For 3840 x 2160 use the crop from (360,360) to (1820,1800) exclusive, centred on black, at most 1.5 frame pixels per source pixel. This gives a 2190 x 2160 image. The central star at (1157,1113), the crossing filament around (1010,965) and the southern ridge near (1520,1530) are suitable for a slow drift within the crop. Avoid magnifying the saturated core. Screen limits are based on stills.

Data: Webb, programme 1238 (PI Michael E. Ressler), from MAST/STScI. Processing: Mind Margins.
