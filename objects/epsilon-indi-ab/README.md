# DS-287 · Epsilon Indi Ab

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [epsilon-indi-ab-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.83.0/epsilon-indi-ab-webb-layers.zip) (3 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a 1,008 × 1,008 px enlargement at six times the native scale.

**168 × 168 px** at 0.10966″ per pixel. The 16-bit RGB master is `webb/out/webb-2-filters.png`.

## Rendering and coverage

The 3 July 2023 observations of JWST GO 2243 combine two MIRI four-quadrant coronagraphic masks. Both released i2d science images have completed KLIP subtraction. F1065C supplies blue and F1550C supplies orange. Both show a source near output pixel (48, 96), roughly 4.1 arcseconds from the nominal stellar position. Its apparent size, diffraction pattern and colour depend on the optics and display stretch. Blue residuals near the mask can be subtraction artifacts.

A black 10 px radius disk excludes the host residuals in both bands and in the control. The disk is a display exclusion, with no superimposed symbol. Two suspect F1550C residuals near (18, 82) and (97, 121) have widths below the expected optical response. Samples above 0.45 MJy/sr within 5 and 4 px respectively are excluded. Both bands use mild smoothing before nonlinear scaling. The 1,008 × 1,008 px display companion enlarges the master sixfold with bicubic interpolation.

Bilinear registration starts from the calibrated SCI images and requires positive WHT support. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. Only the colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 341 positions with incomplete filter support. Those are black in the control. 316 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F1065C | `jw02243-c1003_t001_miri_f1065c-mask1065_i2d.fits` | 2023-07-03 | 3771.844 |
| F1550C | `jw02243-c1004_t001_miri_f1550c-mask1550_i2d.fits` | 2023-07-03 | 3922.363 |

Data from NASA, ESA and CSA's James Webb Space Telescope, retrieved from MAST at STScI. Reference credit to ESA/Webb, NASA, CSA, STScI, E. Matthews (Max Planck Institute for Astronomy). The [published reference](https://esawebb.org/images/weic2421a/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `webb/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2421a.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_287_324_326.py 287 --prep --render --export
```
