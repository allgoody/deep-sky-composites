# DS-306 · Digel Cloud 2S

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [digel-cloud-2s-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.77.0/digel-cloud-2s-webb-layers.zip) (72 MB). 7 grayscale layers, 7 masks, measured-only control, source checksums and processing notes.

Webb GO 1237. NIRCam observation 001 and MIRI observation 003.

**3430 × 2290 px** at 0.0307441″ per pixel. North lies 3.13952° left of vertical. The full-resolution 16-bit RGB master is `webb/out/webb-7-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F115W | `jw01237-o001_t002_nircam_clear-f115w_i2d.fits` | 2023-01-17 | 858.944 | 0.03074 | 63,195 |
| F150W | `jw01237-o001_t002_nircam_clear-f150w_i2d.fits` | 2023-01-17 | 858.944 | 0.03074 | 63,005 |
| F200W | `jw01237-o001_t002_nircam_clear-f200w_i2d.fits` | 2023-01-17 | 858.944 | 0.03074 | 63,166 |
| F356W | `jw01237-o001_t002_nircam_clear-f356w_i2d.fits` | 2023-01-17 | 858.944 | 0.06300 | 99 |
| F444W | `jw01237-o001_t002_nircam_clear-f444w_i2d.fits` | 2023-01-17 | 858.944 | 0.06300 | 90 |
| F770W | `jw01237-o003_t002_miri_f770w_i2d.fits` | 2023-01-17 | 399.604 | 0.11091 | 118 |
| F1280W | `jw01237-o003_t002_miri_f1280w_i2d.fits` | 2023-01-17 | 399.604 | 0.11091 | 102 |

## Rendering and coverage

The 3462 × 2535 tangent plane uses NIRCam short-wave sampling. The master keeps columns 0–3429 and rows 0–2289, zero-based. This excludes the MIRI footprint break at lower right and a thin NIRCam edge. The comparison uses the corresponding crop. F356W defines the grid, with 472 compact-source matches to the release. Independent registration to F356W uses compact-source translations or similarity corrections. A check on 111–440 matched sources per band gave median residuals below 0.2 px on each axis. Longer wavelengths retain their coarser native resolution.

NIRCam short wavelengths supply cool stellar light. F356W and F444W add continuum and strengthen the faint outflow knots, while MIRI contributes red dust. The two off-field NIRCam diffraction spikes cross the top and the lower right. To reduce them the recipe estimates the excess relative to adjacent sky in moving medians along each ray and subtracts a tapered profile. The short-wave detector stripes are reduced using per-column median backgrounds aligned with the readout direction. Faint residuals are possible. Diffraction from bright stars within the frame is retained.

Large short-wave gaps receive no contribution from the affected filters. A 25 px taper to the gap edge reduces abrupt colour changes. The longer-wave measurements continue through these gaps, including one below the bright right-hand star. Small unsupported areas remain in the saturated star cores. At 21 output positions, only MIRI has support. Colour fringes arise around some bright stars where the point spread differs among bands. The final image uses adjusted colour balance and background for display.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

65,287 locations lack one or more bands, including 0 lacking all. Only small gaps use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `webb/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3430 × 2290 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `webb/src-images/` and save the [comparison JPEG](https://cdn.esawebb.org/archives/images/large/weic2422a.jpg) in `webb/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_306_314_344.py 306 --export
```

[Published reference weic2422a](https://esawebb.org/images/weic2422a/) • NASA, ESA, CSA, STScI, M. Ressler (NASA-JPL)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
