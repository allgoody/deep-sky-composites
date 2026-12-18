# Rho Ophiuchi - jets and the cavity around S1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [rho-ophiuchi-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.13.0/rho-ophiuchi-webb-layers.zip) (186 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Red jets cross the dark cloud above a pale arch of dust. S1, the bright star in the lower half, lights up the inside of the cavity. A second group of stars lies near the top, among the red knots.

**Webb NIRCam**, 5552 x 5928 pixels. The field covers about 5.78 x 6.17 arcminutes at 0.0625 arcseconds per pixel. North is 80.6 degrees left of vertical. The right edge is closer to S1 than in the ESA release because the two archival mosaics leave an unobserved notch on that side.

Data: Webb, programme 2739 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.

## Observations

The MAST catalogue and the headers of the calibrated NIRCam level 3 mosaics were checked on 18 December 2026. The March observation covers the southern cloud, and the April association covers the northern jets. Exposure times below are the effective values in each mosaic header. Coverage varies across the field.

| Filter | Light recorded | Display colour | Seconds per mosaic |
| --- | --- | --- | ---: |
| F200W | Starlight and scattered light around 2.0 micrometres | Blue | 2125.872 |
| F335M | The 3.3 micrometre emission feature of polycyclic aromatic hydrocarbons and continuum | Turquoise | 2512.404 |
| F444W | Broad infrared continuum and lines around 4.44 micrometres | Pale yellow | 2125.872 |
| F470N | Molecular hydrogen emission in the jets and nearby continuum at 4.7 micrometres | Red | 4251.762 |

Archive products from 7 to 8 March and 5 to 6 April 2023

- `jw02739-o009_t007_nircam_clear-f200w_i2d.fits`
- `jw02739-o009_t007_nircam_clear-f335m_i2d.fits`
- `jw02739-o009_t007_nircam_clear-f444w_i2d.fits`
- `jw02739-o009_t007_nircam_f444w-f470n_i2d.fits`
- `jw02739-c1000_t000_nircam_clear-f200w_i2d.fits`
- `jw02739-c1000_t000_nircam_clear-f335m_i2d.fits`
- `jw02739-c1000_t000_nircam_clear-f444w_i2d.fits`
- `jw02739-c1000_t000_nircam_f444w-f470n_i2d.fits`

## Reproduction

Run from the workshop root.

```
python -I tools/fetch_rho.py --ref
python -I tools/combine_rho.py --prepare --mosaic
python -I tools/combine_rho.py --build --layers --verify
```

The cache holds the primary headers and the complete SCI and WHT extensions of these eight products, about 3.48 GB. Ranges are validated against the original file sizes. The cropped master is `webb/out/webb-4-filters.png`. Four 16-bit display layers and their mixing recipe in `webb/out/layers/` reconstruct the master exactly.

Archive sky coordinates set the first alignment. Common sources set the orientation against the released image, then stellar centroids refine the relative registration between the two months and the four filters. The final grid matches the long-wave sampling. The finer F200W data are low-pass filtered before resampling. Only observed pixels in each band contribute to the weighted overlap. The March F335M detector step was measured against April in the overlap and corrected before blending. Saturated cores take light from their own rims and isolated missing pixels use surrounding measurements from the same band. A robust row correction reduces F200W read noise. The display stretch is set separately for each filter, followed by a fixed colour mixture, saturation, local brightness contrast and a soft highlight roll-off.

## Comparison and limitations

Compared with [Rho Ophiuchi cloud complex, weic2316a](https://esawebb.org/images/weic2316a/), credited to NASA, ESA, CSA, STScI, K. Pontoppidan (STScI) and A. Pagan (STScI). The reference includes F187N, which is omitted here. We used the release for framing, global stretch guidance and comparison. All image pixels come from the archive data. The matching crop and detailed checks are in `webb/out/comparison.jpg` and `webb/out/crops.jpg`.

The red jets stand out against deeper shadows here. The cloud above S1 is greener, the rim is warmer and the blue haze near the northern cluster is less extensive than in the release. The lower jet leaves the field at the right edge. The finest dust filaments are softer in our version. The bright northern reflection nebula retains a very luminous core despite a second pass that compressed only the highlights.

Some diffraction spikes show coloured dots and brighter star cores are saturated in the exposures. There are faint changes in background level across detector boundaries, especially near the upper left star. A close look at the bright rim also shows some small turquoise speckles. These are easiest to see during a slow push into individual stars. The high-contrast red knots are better targets for a close view.

## Framing for 4K

Pixel positions measured from the top left of the master

- Northern group and reflection nebula around (3480, 980)
- Pair of stars on the right around (4960, 1800)
- Small star inside the arch around (3040, 2925)
- S1 around (3395, 3805)
- Red jet at the right edge near (5540, 4930)

The cloud spans the entire frame. A 3840 x 2160 centre crop can hold the arch and S1 together. For a sustained move, keep at least 2560 x 1440 source pixels in view, about 2.17 times the width-fitted view or 4.12 times the height-fitted view. Still frames at full width and at that limit are in `webb/out/4k.jpg` and `webb/out/4k-push.jpg`. Motion has not been tested.
