# DS-327 · Herbig–Haro 797

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hh-797-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/hh-797-webb-layers.zip) (201 MB). 8 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

Webb NIRCam GO 1257 observation 003.

**4620 × 3590 px** at 0.03123″ per pixel. North lies 104.7° left of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F162M | `jw01257-o003_t005_nircam_f150w2-f162m_i2d.fits` | 2022-08-28 | 300.628 | 0.03124 | 31,241 |
| F164N | `jw01257-o003_t005_nircam_f150w2-f164n_i2d.fits` | 2022-08-28 | 1288.416 | 0.03124 | 30,879 |
| F210M | `jw01257-o003_t005_nircam_clear-f210m_i2d.fits` | 2022-08-28 | 300.628 | 0.03123 | 31,415 |
| F212N | `jw01257-o003_t005_nircam_clear-f212n_i2d.fits` | 2022-08-28 | 644.208 | 0.03123 | 31,446 |
| F323N | `jw01257-o003_t005_nircam_f322w2-f323n_i2d.fits` | 2022-08-28 | 644.208 | 0.06294 | 404 |
| F335M | `jw01257-o003_t005_nircam_clear-f335m_i2d.fits` | 2022-08-28 | 300.628 | 0.06291 | 947 |
| F460M | `jw01257-o003_t005_nircam_clear-f460m_i2d.fits` | 2022-08-28 | 300.628 | 0.06292 | 809 |
| F470N | `jw01257-o003_t005_nircam_f444w-f470n_i2d.fits` | 2022-08-28 | 644.208 | 0.06294 | 399 |

## Rendering and coverage

The native grid follows the short-wave NIRCam sampling. F162M and F164N use F150W2, F323N uses F322W2, and F470N uses F444W in the filter wheel. Residual shifts from compact matches align the measurements to F210M. The full 4632 × 4488 release field includes corners with missing coverage. The matched crop keeps columns 12–4631 and rows 560–4149 (zero-based), including the horizontal shock chain, embedded sources and bright star at right. The top of a separate outflow falls outside this crop.

Faint sky receives stronger noise reduction than bright features. The recipe reduces horizontal detector stripes by comparing source-clipped row means with their vertically smoothed values. Some striping and background steps remain. The shorter wavelengths supply violet and blue, with F323N in cyan. F335M traces the faint background in blue-green, shifting toward green in the bright regions. The mask for the colour transition to long-wave support tapers over 45 native pixels. F460M and F470N supply warm continuum and line emission.

The `webb-8-filters-small.png` companion is an area reduction to 3840 × 2984 px. The comparison uses the same crop in `reference-crop.jpg`.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

33,218 locations lack one or more bands, including 0 lacking all. Two small side notches lack the short-wave quartet. Their colour contribution tapers to zero there and only the four observed long-wave bands supply the display. Other missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 4620 × 3590 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/potm2311a.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_296_327_332.py 327 --export
```

[Published reference potm2311a](https://esawebb.org/images/potm2311a/) • ESA/Webb, NASA & CSA, T. Ray (Dublin Institute for Advanced Studies)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
