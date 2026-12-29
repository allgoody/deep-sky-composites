# DS-324 · Titan

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [titan-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.83.0/titan-webb-layers.zip) (3 MB). 5 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes the [2,400 × 800 px Titan triptych](auxiliary/webb-3-filters-triptych.png) showing the colour image, F212N and F164N at 16× display scale.

**50 × 50 px** at 0.03063″ per pixel. The 16-bit RGB master is `webb/out/webb-3-filters.png`.

## Rendering and coverage

JWST GO 1251 observed the moving target on 11 July 2023. The left panel of the release uses the same blue F140M, green F150W and red F200W mapping. The three i2d product start times span approximately 99 minutes. WCS sets orientation and a disk centroid measured at several thresholds registers each filter independently. The disk spans approximately 28 native samples. Channel-specific contrast curves, mild local contrast and highlight compression bring out the dark region and the bright limb.

The two other panels use additional NIRCam measurements in F212N and F164N. Their separate orange scales emphasize bright limb structure. These observations extend the time span to about 160 minutes. The two supplementary bands have their own native masks and layers and do not enter the RGB master or its control. The 800 × 800 px display and each of the three panels in the 2,400 × 800 px triptych are bicubic enlargements by 16. The reference crop shows only the first panel. No Keck observations enter this rendering.

Bilinear registration starts from the calibrated SCI images and requires positive WHT support. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. Only the colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 0 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F140M | `jw01251-o003_t001_nircam_clear-f140m-sub160p_i2d.fits` | 2023-07-11 | 83.592 |
| F150W | `jw01251-o003_t001_nircam_clear-f150w-sub160p_i2d.fits` | 2023-07-11 | 100.311 |
| F200W | `jw01251-o003_t001_nircam_clear-f200w-sub160p_i2d.fits` | 2023-07-11 | 100.311 |
| F212N-extra | `supplement/jw01251-o003_t001_nircam_clear-f212n-sub160p_i2d.fits` | 2023-07-11 | 267.495 |
| F164N-extra | `supplement/jw01251-o003_t001_nircam_f150w2-f164n-sub160p_i2d.fits` | 2023-07-11 | 267.495 |

Data from NASA, ESA and CSA's James Webb Space Telescope, retrieved from MAST at STScI. Reference credit to NASA, ESA, CSA, STScI, Keck Observatory. The [published reference](https://esawebb.org/images/weic2511a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `webb/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2511a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_287_324_326.py 324 --prep --render --export
```
