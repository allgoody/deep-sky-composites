# DS-296 · UGC 2369

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ugc-2369-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/ugc-2369-hubble-layers.zip) (53 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC GO 10592 visit 11.

**3392 × 2291 px** at 0.05″ per pixel. North lies 107.2° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F435W | `hst_10592_11_acs_wfc_f435w_j9cv11_drc.fits` | 2006-07-22 | 1260.000 | 0.05000 | 1,266 |
| F814W | `hst_10592_11_acs_wfc_f814w_j9cv11_drc.fits` | 2006-07-22 | 720.000 | 0.05000 | 17,170 |

## Rendering and coverage

The two ACS measurements span a red and a blue passband. The green channel is a synthetic blend of both. The native field matches the full release frame. A residual translation (+10.09, −1.98 px) aligns F435W to F814W, estimated from 274 compact matches. Four empirical sky levels per band are blended across detector boundaries before smoothing faint backgrounds. A flexible asinh stretch keeps the dim tidal bridge visible around the bright nuclei.

The recipe flags compact positive spikes using a local median and a cross-filter test, with additional checks in the inter-chip strip. The masks in `masks/rejected-*.png` show the excluded areas in white. Real unresolved sources with unusual colours can trigger the rejection. Some faint detector noise remains.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

18,431 locations lack one or more bands, including 5 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3392 × 2291 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1931a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_296_327_332.py 296 --export
```

[Published reference potw1931a](https://esahubble.org/images/potw1931a/) • ESA/Hubble & NASA, A. Evans

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
