# NGC 3256 — Webb in seven filters

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [ngc-3256-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.9.0/ngc-3256-webb-layers.zip) (74 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Review candidate `webb/out/webb-7-filters.png` is 3860 × 3200 pixels, 0.031334 arcsec per pixel (121 × 100 arcsec). North is 52.96° left of up. The pixel grid follows the ESA/Webb view with 110 pixels removed on the left and 25 on top to keep the illuminated field clear of the detector edges.

Data: JWST, programme 1328 (PI Lee Armus), from MAST/STScI. Processing: Mind Margins.

## Sources

Checked 2026-12-18 against MAST and the Level 3 i2d FITS headers. NIRCam module B, 27 December 2022, 579.786 s per filter. MIRI, 25 December 2022, 990.690 s in F560W and 324.681 s each in F770W and F1500W. The seven local cut-down FITS products total 485,873,280 bytes. They retain the full primary header and full-resolution SCI and WHT planes.

| Product | Main signal in this field | Display colour |
| --- | --- | --- |
| jw01328-o012_t019_nircam_clear-f150w_i2d.fits | Near-infrared starlight | Blue |
| jw01328-o012_t019_nircam_clear-f200w_i2d.fits | Starlight and compact clusters | Cyan |
| jw01328-o012_t019_nircam_clear-f335m_i2d.fits | 3.3 µm aromatic dust feature and continuum | Gold |
| jw01328-o012_t019_nircam_clear-f444w_i2d.fits | Starlight and hot dust | Amber |
| jw01328-o029_t019_miri_f560w_i2d.fits | Dust and stellar continuum | Orange |
| jw01328-o029_t019_miri_f770w_i2d.fits | Aromatic dust features | Red |
| jw01328-o029_t019_miri_f1500w_i2d.fits | Warm dust continuum | Deep red |

## Reproduce from the lab root

```powershell
python -I tools/fetch_ngc3256.py
python -I tools/combine_ngc3256.py --register --clean --layers
```

The fetcher's optional `--all` also saves the rest of each archive container. Add `--redo` to the combine command to regenerate intermediate arrays. The seven 16-bit grey layers in `webb/out/layers/` already include the individual filter stretches. The JSON recipe records their display colours, scaling and shared tone curve. The script reopens the layers and checks that they reproduce the master pixel for pixel.

The script estimates readout stripes from faint rows of the NIRCam mosaics, aligns each exposure product by WCS and field sources, estimates sky from the outskirts, discounts isolated detector spikes, softens noise in faint areas and raises local contrast. Against the reference, NIRCam's median matched-source residuals are 0.19 to 0.36 pixels. MIRI's are 0.58 to 0.97 pixels against the corrected F444W mosaic. All colour and brightness come from the FITS files.

## Review and limitations

Compared with [Clash of the Titans, potm2306a](https://esawebb.org/images/potm2306a/), ESA/Webb, NASA & CSA, L. Armus, A. Evans. See `webb/out/comparison.jpg` for the matched field and `webb/out/crops.jpg` for one-to-one details. The twin bright centres, knots along the curved inner arm, lower dust loop and foreground diffraction spikes align. The press view has a smoother, brighter outer envelope and more detail in the brightest dust. This version has darker sky, stronger blue starlight and more visible grain in the outer arms.

The nuclei are saturated in some infrared bands. Small internal holes take the brightest valid same-filter rim for bright sources and the median rim elsewhere. Their central brightness is unreliable. MIRI covers the main system and fades out near the boundaries of its smaller footprint. The outer field uses NIRCam alone. Fine readout structure and grain remain in faint regions. Avoid extreme magnification of the nuclei.

For a 3840 × 2160 frame use `webb/out/4k.jpg` as a native-scale guide. Move from the spiked star at (760, 2345) past the bright knot at (1815, 2075) to the central pair near (2245, 1660) and (2380, 1755). Coordinates start at top left. Limit a 4K move to 1× at full width or about 1.48× from a height-fitted opening. Still frames only.
