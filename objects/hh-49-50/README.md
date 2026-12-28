# DS-295 · Herbig–Haro 49/50

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- Full-resolution RGB16 image (4,152 × 4,988 px) [hh-49-50-webb-5-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/hh-49-50-webb-5-filters-full.png)
- [hh-49-50-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/hh-49-50-webb-layers.zip) (152 MB). 5 grayscale layers, 5 masks, measured-only control, source checksums and processing notes.

JWST GO 6558, NIRCam observation 026 and MIRI observation 027. PI Macarena García Marín.

**4152 × 4988 px** at 0.030745″ per pixel. North lies 155.365° right of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-5-filters.png`.

## Inputs

Calibrated MAST products, checked against `webb/src-images/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F200W | `jw06558-o026_t001_nircam_clear-f200w_i2d.fits` | 2024-08-06 | 1889.672 | 0.03075 | 40 |
| F335M | `jw06558-o026_t001_nircam_clear-f335m_i2d.fits` | 2024-08-06 | 2233.248 | 0.06300 | 76 |
| F444W | `jw06558-o026_t001_nircam_clear-f444w_i2d.fits` | 2024-08-06 | 1889.672 | 0.06300 | 105 |
| F470N | `jw06558-o026_t001_nircam_f444w-f470n_i2d.fits` | 2024-08-06 | 2748.616 | 0.06303 | 6 |
| F770W | `jw06558-o027_t001_miri_f770w_i2d.fits` | 2024-08-06 | 4750.864 | 0.11091 | 0 |

## Rendering and coverage

F200W contributes blue, F335M cyan, F444W green, F470N warm orange and F770W red. F470N uses the narrow pupil element with the F444W blocking filter. The spiral at the tip of the jet is a distant background galaxy.

The orientation and scale follow 106 matched F200W stars in the comparison field. Two MIRI pointing corrections use similarity fits to 18 and 23 F444W stars, blended in the overlap. Long-wave NIRCam and MIRI samples retain their coarser intrinsic resolution on the short-wave grid. The top 56 rows are excluded because of a narrow MIRI coverage gap.

A broad background model uses the 26th percentile in 120 px cells, followed by median smoothing and grayscale opening. A bounded running row correction reduces NIRCam striping. The stretch favours the fine F444W structure. Residual background fluctuations, saturation gaps in stellar cores and diffraction spikes remain. The background treatment can attenuate diffuse emission.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

123 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 4152 × 4988 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2506a.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_292_295_303.py 295 --export
```

[Published reference weic2506a](https://esawebb.org/images/weic2506a/) • NASA, ESA, CSA, STScI

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
