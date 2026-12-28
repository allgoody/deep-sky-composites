# DS-292 · NGC 7129

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Master** (11,862 × 11,060 px) [ngc-7129-webb-6-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/ngc-7129-webb-6-filters-full.png) · SHA-256 `97b01cb0783e5bf214b18ad69dc30c84c2f65ad6eeafd706c4ea13ce837226b7`
- **Measured-only control** (11,862 × 11,060 px) [ngc-7129-webb-measured-only.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/ngc-7129-webb-measured-only.png) · SHA-256 `2f96534d74bd1bc29e62be76647d37f247ed154d11e1ae3fea39369bb770c400`
- [Smaller RGB16 copy](auxiliary/webb-6-filters-small.png) (4,096 × 3,819 px)
- [ngc-7129-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/ngc-7129-webb-layers.zip) (847 MB). 6 grayscale layers, 6 masks, source checksums and processing notes. The full-resolution measured-only control is linked separately.

JWST GO 12491, NIRCam observation 001. PI Macarena García Marín.

**11862 × 11060 px** at 0.031369″ per pixel. North lies 148.283° right of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-6-filters.png`.

## Inputs

Calibrated MAST products, checked against `webb/src-images/inputs-sha256.json`. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F115W | `jw12491-o001_t001_nircam_clear-f115w_i2d.fits` | 2025-12-17 | 2512.404 | 0.03123 | 2,232 |
| F187N | `jw12491-o001_t001_nircam_clear-f187n_i2d.fits` | 2025-12-17 | 4251.762 | 0.03122 | 918 |
| F200W | `jw12491-o001_t001_nircam_clear-f200w_i2d.fits` | 2025-12-17 | 2125.872 | 0.03123 | 3,064 |
| F335M | `jw12491-o001_t001_nircam_clear-f335m_i2d.fits` | 2025-12-17 | 2512.404 | 0.06290 | 7,644 |
| F444W | `jw12491-o001_t001_nircam_clear-f444w_i2d.fits` | 2025-12-17 | 2125.872 | 0.06291 | 14,718 |
| F470N | `jw12491-o001_t001_nircam_f444w-f470n_i2d.fits` | 2025-12-17 | 4251.762 | 0.06294 | 1,898 |

## Rendering and coverage

F115W and F187N contribute blue, F200W cyan, F335M yellow, F444W and F470N red. F470N uses the narrow pupil element with the F444W blocking filter. The recipe enhances relative molecular emission with a positive F470N excess above the neighbouring continuum. This is a display treatment and does not provide calibrated line fluxes.

The orientation, centre and scale use a fit to field-star positions in the published comparison. A 48 px trim on all four sides excludes edge gaps. Short and long wavelengths retain their respective angular resolution on the common display grid. A clipped along-column average reduces detector bands while limiting the contribution of bright filaments to the fitted offsets. Short-wave signal lifts the cool reflection nebula. A local contrast adjustment uses F335M to reveal the bright shell. Some faint background banding and instrumental diffraction remain visible. Saturated stellar cores with missing support contain same-filter estimates and cannot constrain peak brightness.

The full image uses overlapping strips with the same stretch in every strip. `webb/out/webb-6-filters-small.png` is a reduced 16-bit companion. The dimensions manifest records both sizes.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

19,059 locations lack one or more bands, including 106 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 11862 × 11060 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2620a.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_292_295_303.py 292 --export
```

[Published reference weic2620a](https://esawebb.org/images/weic2620a/) • NASA, ESA, CSA, STScI. Image processing by A. Pagan (STScI).

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
