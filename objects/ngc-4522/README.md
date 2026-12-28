# DS-380 · NGC 4522

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4522-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.78.0/ngc-4522-hubble-layers.zip) (104 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC GO 9773 visits 01 and 02.

**3666 × 3666 px** at 0.05″ per pixel. North lies 56.7724° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F435W | `hst_9773_02_acs_wfc_f435w_j8r102_drc.fits` | 2003-11-23 | 7356.000 | 0.05000 | 3 |
| F606W | `hst_9773_01_acs_wfc_f606w_j8r101_drc.fits` | 2003-11-21 | 2358.000 | 0.05000 | 14 |
| F814W | `hst_9773_01_acs_wfc_f814w_j8r101_drc.fits` | 2003-11-21 | 2268.000 | 0.05000 | 6 |

## Rendering and coverage

The output follows native ACS/WFC sampling. Field angle and centre were refined with 221 compact matches to the release. Small similarity corrections to F435W and F814W were estimated from 469 and 345 matches to F606W.

The recipe subtracts empirical sky levels by detector quadrant with soft transitions. F435W drives blue, F606W green and F814W red. Gentle smoothing of faint colour noise and local contrast enhancement retain the dust lanes and faint blue sources beyond the disk. Some faint detector noise remains.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

15 locations lack one or more bands, including 3 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3666 × 3666 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0911b.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_291_371_380.py 380 --export
```

[Published reference heic0911b](https://esahubble.org/images/heic0911b/) • NASA & ESA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
