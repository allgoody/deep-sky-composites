# DS-310 · NGC 330

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-330-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.75.0/ngc-330-hubble-layers.zip) (93 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

HST WFC3/UVIS GO 13727 and GO 14710.

**3817 × 3672 px** at 0.03962″ per pixel. North lies 28.3° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F225W | `hst_13727_03_wfc3_uvis_f225w_ick003_drc.fits` | 2015-07-26 | 4860.000 | 0.03962 | 8,560 |
| F336W | `hst_13727_03_wfc3_uvis_f336w_ick003_drc.fits` | 2015-07-26 | 3795.000 | 0.03962 | 21,931 |
| F656N | `hst_14710_03_wfc3_uvis_f656n_id6i03_drc.fits` | 2017-07-03 | 1440.000 | 0.03962 | 71,289 |
| F814W | `hst_14710_03_wfc3_uvis_f814w_id6i03_drc.fits` | 2017-07-03 | 770.000 | 0.03962 | 6,044 |

## Rendering and coverage

The master keeps columns 48–3864 and rows 15–3686 (zero-based), trimming thin detector edges. Median residuals relative to F336W are within 0.1 px along each axis across 764–1,973 compact-source matches per band. The two programmes observed roughly two years apart.

The UV and near-UV data carry the blue stars. F814W supplies amber, while F656N contributes a separate red component, including a smoothed map that caps bright stellar profiles. The diffuse red patch in the upper right is visible in F656N. This is a display of narrowband intensity with continuum still present. Saturation and diffraction spikes remain around bright stars.

A local median and a cross-filter comparison flag isolated bright excursions. The masks in `masks/rejected-*.png` show exclusions in white. The test can also flag real, unusually coloured compact objects. The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support when they cover at least half the interpolation kernel.

White in `masks/rejected-*.png` marks excluded measurements. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

102,090 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3817 × 3672 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw2126a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_310_328_342.py 310 --export
```

[Comparison source potw2126a](https://esahubble.org/images/potw2126a/) • ESA/Hubble & NASA, J. Kalirai, A. Milone

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
