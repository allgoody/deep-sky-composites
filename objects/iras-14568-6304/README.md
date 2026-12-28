# DS-336 · IRAS 14568−6304

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [iras-14568-6304-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.74.0/iras-14568-6304-hubble-layers.zip) (50 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC GO 10536, visit 05.

**3909 × 1776 px** at 0.05″ per pixel. North lies 94.8° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F606W | `hst_10536_05_acs_wfc_f606w_j9fj05_drc.fits` | 2006-07-20 | 694.000 | 0.05000 | 6,020 |
| F814W | `hst_10536_05_acs_wfc_f814w_j9fj05_drc.fits` | 2006-07-20 | 694.000 | 0.05000 | 1,183 |

## Rendering and coverage

The output keeps columns 63–3971 and rows 0–1775 on the projected grid, excluding the two detector edges that lack data. Relative alignment of 460 matched sources agrees with the WCS within 0.1 px in median. F606W drives blue and F814W drives amber with a blended green channel. The adaptive smoothing preserves bright structure in the fan and reduces dark-sky noise. The recipe estimates two additive column trails with a rolling median of the profile relative to both sides, preserving measured support. Faint residuals and a small arc near the lower edge remain.

Sharp isolated positive excursions are flagged by comparison against the same-band local median and a broader envelope in the other filter. The white areas in `masks/rejected-*.png` show the exclusions. A real source with unusual colour may trigger this test.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

7,203 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3909 × 1776 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1421a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_323_336_345.py 336 --export
```

[Published reference potw1421a](https://esahubble.org/images/potw1421a/) • ESA/Hubble & NASA. Acknowledgements to R. Sahai (Jet Propulsion Laboratory), Serge Meunier.

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
