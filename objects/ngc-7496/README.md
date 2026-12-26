# NGC 7496 – Webb in eight bands

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-7496-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-7496-webb-layers.zip) (269 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up, measured-only control, coverage masks, shifts, geometry and rendering settings.

The 3,657 × 4,133 px RGB16 field follows [ESA/Webb weic2403t](https://esawebb.org/images/weic2403t/). Credit NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team. The reference was used for comparison and framing only.

## Sources and registration

Eight public MAST i2d mosaics from JWST programme 2107 cover this galaxy on 6 July 2022. NIRCam observation 041 supplied F200W, F300M, F335M and F360M. MIRI observation 038 supplied F770W, F1000W, F1130W and F2100W. F200W adds stellar detail to the seven bands in the published filter table. The master uses 0.0315 arcsec per pixel. The input scales are approximately 0.03075 arcsec for F200W, 0.063 for the other NIRCam bands and 0.111 for MIRI. The resampled dust emission retains the coarser native resolution.

World-coordinate reprojection weights each sample by its input weight. Correlation of compact features and dust ridges showed that the NIRCam images agreed to within 0.4 output pixel in the median. F335M emission after continuum subtraction aligned with F770W across 87 patches after a shift of about 3.6 pixels in the vertical direction. The remaining MIRI shifts use common dust structures against F770W. Geometry and shifts are recorded separately.

## Colour and coverage

The RGB display weights NIRCam toward cyan and MIRI toward warm red. Per-band sky offsets, nonlinear stretches, a modest reduction of stellar continuum in the red channel, local contrast and a soft highlight rolloff reveal faint dust and compress the bright nucleus. The four MIRI mosaics share a narrow dark stripe across the nucleus. Its fitted profile is absent from NIRCam. For the colour display only, the recipe compensates for the median depression in the outer sky with a smooth additive correction along that stripe. Peak adjustments are 0.165, 0.125, 0.282 and 0.784 MJy/sr in order of increasing wavelength. Diffuse brightness near the stripe is uncertain. The registered grayscale layers omit this display correction.

All positions have measured support in at least one band. At 1,187 pixels (0.00785%) one or more bands lack support, principally at the nucleus. The bright rims around these holes suggest saturation, but the mosaics lack pixel-level DQ confirmation. The master uses only the available bands there, tapering affected filters over seven pixels at mask edges and renormalizing channel weights. Neither a clipped replacement nor reconstructed structure is inserted. Apparent colour near the nucleus is less reliable. White in the eight masks indicates positive weight, and missing measurements are black in the corresponding 16-bit grayscale layers. The 3,657 × 4,133 px control `measured-only.png` blacks out every location lacking any of the eight measurements. A 1,100 × 860 px detail accompanies the full view. Use original calibrated images for quantitative analysis.

## Recovery

Restore the eight files from the provenance and SHA-256 records under `objects/ngc-7496/webb/src-images/`, with the source record as `prefetch-provenance.json`. Put `shifts.json` and `render-settings.json` in `objects/ngc-7496/webb/out/`. From the workshop root run the following commands.

```
python -I tools/prepare_phangs_week2.py --id 195 --shifts objects/ngc-7496/webb/out/shifts.json --force
python -I tools/combine_week2_163_195.py --id 195 --settings objects/ngc-7496/webb/out/render-settings.json --export
```
