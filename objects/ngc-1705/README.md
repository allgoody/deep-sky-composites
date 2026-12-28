# DS-371 · NGC 1705

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1705-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.78.0/ngc-1705-hubble-layers.zip) (106 MB). 7 grayscale layers, 14 masks, measured-only control, source checksums and processing notes.

HST WFC3/UVIS GO 13364 visit 57 and GO 13773 visit 31.

**3891 × 1934 px** at 0.03962″ per pixel. North lies 46.9661° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-7-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F275W | `hst_13364_57_wfc3_uvis_f275w_icdm57_drc.fits` | 2013-09-04 | 2382.000 | 0.03962 | 901 |
| F336W | `hst_13364_57_wfc3_uvis_f336w_icdm57_drc.fits` | 2013-09-04 | 1119.000 | 0.03962 | 499 |
| F438W | `hst_13364_57_wfc3_uvis_f438w_icdm57_drc.fits` | 2013-09-04 | 965.000 | 0.03962 | 314 |
| F555W | `hst_13364_57_wfc3_uvis_f555w_icdm57_drc.fits` | 2013-09-04 | 1143.000 | 0.03962 | 1,033 |
| F814W | `hst_13364_57_wfc3_uvis_f814w_icdm57_drc.fits` | 2013-09-04 | 989.000 | 0.03962 | 1,161 |
| F547M | `hst_13773_31_wfc3_uvis_f547m_icnk31_drc.fits` | 2015-08-16 | 554.000 | 0.03962 | 12,290 |
| F657N | `hst_13773_31_wfc3_uvis_f657n_icnk31_drc.fits` | 2015-08-16 | 1545.000 | 0.03962 | 1,165 |

## Rendering and coverage

The image uses the WFC3/UVIS scale. It keeps columns 18–3908 and rows 90–2023 of the 3919 × 2192 projection, zero-based. This avoids incomplete exposure and numerous sharp detector hits along the top and bottom edges. A matching crop appears in the comparison. The framing follows 239 compact matches to the release. GO 13773 supplements are stored with their own manifest under `hubble/src-images/supplement/`. Small similarity corrections to F547M and F657N use 176 and 215 compact matches to F555W respectively.

Shorter wavelengths supply blue starlight. F555W and F547M supply green, and F814W supplies red. To isolate the H-alpha plus [N II] filaments, the recipe estimates the optical continuum from a 40/60 mix of F547M and F555W with F814W, scaling by relative PHOTFLAM and interpolating with weights of 58% and 42%. The excess in F657N is shown in red. This approximate subtraction is for display. It may leave residuals around individual stars.

The central star cluster saturates several broad bands. The recipe tapers the line contribution in very bright stellar cores and brings their colours toward a neutral luminance using the measured F547M signal. Sharp isolated peaks are screened using contrast and a neighbouring filter. White values in `masks/rejected-*.png` show exclusions. Some compact sources and faint detector hits can be ambiguous.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

15,659 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3891 × 1934 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw2205a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_291_371_380.py 371 --export
```

[Published reference potw2205a](https://esahubble.org/images/potw2205a/) • ESA/Hubble & NASA, R. Chandar

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
