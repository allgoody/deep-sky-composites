# M1-67 around Wolf-Rayet 124

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file `m1-67-webb-layers.zip` (156 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The ten-filter Webb image is `webb-nircam-miri-10-filters.png`. The 4,096 × 3,584 pixel frame spans 125.95 × 110.21 arcseconds at 0.03075 arcsec/pixel. North is 40.6° right of vertical. The centre is RA 19h 11m 31.02s, Dec +16° 51′ 37.29″ (J2000).

## Data

FITS primary headers and science extensions checked 17 December 2026. Webb programme 2730, PI Klaus M. Pontoppidan. The six NIRCam mosaics are from 3 June 2022 and the four MIRI mosaics from 10 June 2022. MAST level 3 images in MJy/sr, with 32 associated CRF exposures for each of the three shortest bands. The band descriptions indicate sensitivity, without claiming detection of a particular molecule. Filter descriptions and geometry were checked against [ESA/Webb weic2307a](https://esawebb.org/images/weic2307a/).

| Filter | Band | Display hue | MAST file |
|---|---|---|---|
| F090W | 0.90 μm starlight | Violet | `jw02730-o001_t013_nircam_clear-f090w_i2d.fits` |
| F150W | 1.50 μm starlight | Blue | `jw02730-o001_t013_nircam_clear-f150w_i2d.fits` |
| F210M | 2.10 μm near-IR continuum | Sky blue | `jw02730-o001_t013_nircam_clear-f210m_i2d.fits` |
| F335M | 3.35 μm continuum and PAH band | Cyan | `jw02730-o001_t013_nircam_clear-f335m_i2d.fits` |
| F444W | 4.44 μm broad infrared emission | Turquoise | `jw02730-o001_t013_nircam_clear-f444w_i2d.fits` |
| F470N | 4.70 μm molecular hydrogen band | Yellow-green | `jw02730-o001_t013_nircam_f444w-f470n_i2d.fits` |
| F770W | 7.7 μm PAH band and dust | Gold | `jw02730-o002_t013_miri_f770w_i2d.fits` |
| F1130W | 11.3 μm PAH band and dust | Orange | `jw02730-o002_t013_miri_f1130w_i2d.fits` |
| F1280W | 12.8 μm mid-IR continuum and lines | Orange-red | `jw02730-o002_t013_miri_f1280w_i2d.fits` |
| F1800W | 18 μm thermal dust, silicate band | Red | `jw02730-o002_t013_miri_f1800w_i2d.fits` |

## Reproduce from the lab root

The local NIRCam filenames are `nircam_<filter>_i2d.fits` (lowercase filter). The MIRI files retain the archive names. Use `webb/src-images/weic2307a-published.jpg` only for comparison.

```powershell
$root='objects/m1-67/webb'; foreach($f in 'f090w','f150w','f210m'){ python -I tools/match_webb_bg.py "$root/src-images/nircam_${f}_i2d.fits" "$root/src-images/crf-$f" "$root/out/$f.fits" --iter 2; if ($LASTEXITCODE) {break} }
python -I tools/combine_wr124.py --layers
```

With the same calibrated inputs, add `--reuse` to read the registered planes. Use `--reuse --preview` for a quarter-scale stretch check. The ten stretched 16-bit grayscale layers, ten reduced blur maps and JSON with precise RGB coefficients and finishing settings are under `webb/out/layers/`. The optional `wr124-player.patch` packs blur maps in one array texture for the documentary player. It is separate from the composite and has not been applied to the video repository.

## Alignment and processing

The detector cross has data in all three short bands. Two rounds of row and amplifier matching were applied to each. Small internal holes take the median of their own rim, larger saturated holes a bright rim percentile. F470N also had finite negative dropouts inside bright cores. Pixels below zero with a 3 × 3 median above 20 MJy/sr use the same rim rule. Where bicubic interpolation fell below 10% of a positive bilinear sample above 3 MJy/sr, F470N uses the bilinear value. No layer supplies missing sky for a different filter. Horizontal detector bands are subtracted on NIRCam images. A mild Gaussian smoothing tapers out with increasing local brightness. The WCS resampling transform was checked against a 9 × 9 grid across the field. The initial MIRI F770W positions were displaced by −22.6, −12.3 pixels relative to NIRCam F335M across 28 matched field sources. A single +22.6, +12.3 pixel alignment correction is included in the MIRI resampling. The crop avoids a corner with missing MIRI coverage.

Each band has its own sky floor, soft toe, asinh stretch and highlight roll-off. The stretched planes add with one hue per band in wavelength order. A common local brightness contrast adjustment and saturation curve precede the final soft shoulder. There is no painted colour, spatial hand mask, deconvolution or AI enhancement.

## Comparison and camera notes

The image pairs in `webb/out/compare.jpg`, `compare-full.jpg` and `crops.png` place our version on the left and ESA/Webb on the right, with an approximate crop match. The press reference (NASA, ESA, CSA, STScI, Webb ERO Production Team) assigns primary colours separately within each instrument. Our continuous ten-band palette gives copper and gold to the shell, with blue-white stars. The cavities, knots fanning out to the upper right, two strong stellar spike patterns and bright lower filaments agree. The press version has more purple in the faint outer gas, brighter outer wisps and less glare around the brightest stars.

- WR 124 is near (2,153, 1,835). The other bright star to its lower left lies near (1,120, 2,120). Both have clipped cores and strong diffraction spikes. Light in the patched core pixels is unsuitable for photometry. A long blue spike from a star outside the crop enters the bottom edge.
- Start with the complete view (`frame-whole.png`, 2,469 px across in a UHD frame) and move toward the gold ridge around (2,550, 1,415) or lower condensations near (1,940, 2,610). Hold at native sampling (`frame-shell.png`). Use 1.5 frame px per master pixel as the brief limit (`frame-core.png`), since the dust is softer than the stars and the bright cores lose detail. The MIRI resolution remains coarser than NIRCam after reprojection. No motion render was tested.

Data: James Webb Space Telescope, programme 2730 (PI Klaus M. Pontoppidan), from MAST/STScI. Processing: Mind Margins.
