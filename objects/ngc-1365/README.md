# NGC 1365 – Webb in eight bands

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (5,238 × 4,171 px) [ngc-1365-webb-8-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-1365-webb-8-filters-full.png) · SHA-256 `2596b41d9ebb6974b630ec276c6b8cba84bb318f9502046e004c1b35bd2854fa`
- **Measured-only control** (5,238 × 4,171 px) [ngc-1365-webb-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-1365-webb-measured-only.png) · SHA-256 `c4b419caf669074ea41a600e6ef2262def57cd9bb160e17f778e1e316ef39081`
- **Filter layers (webb):** [ngc-1365-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-1365-webb-layers.zip) (279 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes eight coverage masks and a separate mask for the 46 white display pixels at the saturated nucleus. Both full-size PNGs are linked above.

The 5,238 × 4,171 px RGB16 image shows the nuclear ring, bar and adjacent spiral structure. The field follows [ESA/Webb weic2403f](https://esawebb.org/images/weic2403f/), credit NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team. The published image served only for framing and comparison.

## Sources and registration

Eight JWST programme 2107 mosaics from MAST cover this galaxy on 13 August 2022. NIRCam observation 021 supplied F200W, F300M, F335M and F360M. MIRI observation 003 supplied F770W, F1000W, F1130W and F2100W. F200W adds stellar detail to the published seven-band selection. The output grid samples 0.0315 arcsec per pixel. The native scales are approximately 0.03075 arcsec for F200W, 0.063 for the other NIRCam filters and 0.111 for MIRI. The dust images retain their lower resolution.

Reprojection uses the celestial WCS and the weights of the input mosaics. Median offsets between NIRCam filters were below 0.1 output pixel. Continuum-subtracted F335M structure matched F770W over 91 patches after a translation of 0.48 pixels right and 3.43 down. The other MIRI bands were aligned using common dust features against F770W. Small residual offsets and detector streaks may remain.

## Saturation and coverage

Of the 4,527 positions missing at least one filter, 4,481 have measurements in other bands. The RGB mix uses available bands with renormalized weights and an eight-pixel transition near each affected edge. The eight band masks show positive weights in white. Missing samples in the grayscale layers remain black.

At **46 central pixels** none of the mosaics has usable data. The master marks these positions with flat white display clipping. They appear in white in `clipped-core.png`. No internal structure or flux is estimated there. The 5,238 × 4,171 px `measured-only.png` control leaves all 4,527 positions with incomplete coverage black.

The nucleus falls near RA 53.401565°, Dec −36.140399°. Two contributing detector exposures show the [JWST SATURATED flag](https://jwst-pipeline.readthedocs.io/en/2.0.1/jwst/references_general/references_general.html) within five detector pixels of that point. The F200W file `jw02107021002_02101_00001_nrcb3_o021_crf.fits` has 78 flagged samples there and the F770W file `jw02107003003_03101_00001_mirimage_o003_crf.fits` has 81. These spot checks used header and data quality ranges only. The detector exposures supply no colour or brightness to this rendering.

## Rendering and recovery

NIRCam light supplies cyan and blue, with F200W reducing the stellar continuum in the red channel. MIRI traces warmer dust. Per-band sky offsets, nonlinear stretches and local contrast reveal the compact knots. The highlight rolloff retains part of each channel’s pre-compression contrast where the filters have support. The central detail measures 1,300 × 950 px. Use the original calibrated products for quantitative work.

Restore the eight files from the provenance and SHA-256 records under `objects/ngc-1365/webb/src-images/`, with the source record as `prefetch-provenance.json`. Put `shifts.json` and `render-settings.json` in `objects/ngc-1365/webb/out/`. From the workshop root run the following commands.

```
python -I tools/prepare_phangs_week2.py --id 163 --shifts objects/ngc-1365/webb/out/shifts.json --force
python -I tools/combine_week2_163_195.py --id 163 --settings objects/ngc-1365/webb/out/render-settings.json --export
```
