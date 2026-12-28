# DS-284 · NGC 4552 (Messier 89)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4552-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/ngc-4552-hubble-layers.zip) (12 MB). 2 grayscale layers, 2 masks, measured-only control, source checksums and processing notes.

HST WFPC2 GO 6099 visit 08 and GO 5454 visit 5A.

**1425 × 1038 px** at 0.0999″ per pixel. North lies 129.5° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F555W | `hst_6099_08_wfpc2_pc_f555w_u30708_drz.fits` | 1996-04-08 | 2400.000 | 0.04553 | 3,675 |
| F555W | `hst_5454_5a_wfpc2_pc_f555w_u2bm5a_drz.fits` | 1995-11-16 | 1000.000 | 0.04553 | combined above |
| F814W | `hst_6099_08_wfpc2_pc_f814w_u30708_drz.fits` | 1996-04-08 | 1500.000 | 0.04555 | 3,118 |
| F814W | `hst_5454_5a_wfpc2_pc_f814w_u2bm5a_drz.fits` | 1995-11-17 | 460.000 | 0.04555 | combined above |

## Rendering and coverage

The 0.0999″ scale matches the wide-field detectors. The archive grid samples at the finer planetary camera scale. Trimming 31 bottom rows reduces a diffraction spike from an off-field source. A faint diagonal trace remains at bottom right. F814W maps to red, F555W to blue and both to green.

GO 5454 restores the missing upper right corner. A translation of (+10.43, +1.01) pixels aligns the second visit using field stars. The rendering matches sky level and gain in the overlap, then tapers the blend over 54 pixels. A residual 4–6% brightness step at the planetary camera seam called for a 4.9% gain correction tapered over 73 pixels. Additional weight goes to the second visit within 19 pixels of that seam. Grain and small brightness differences can remain. Counts of missing pixels reflect combined coverage.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

4,198 locations lack one or more bands, including 2,595 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1425 × 1038 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and its `supplement/` subdirectory and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1902a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_284_309_325.py 284 --export
```

[Published reference potw1902a](https://esahubble.org/images/potw1902a/) • ESA/Hubble & NASA, S. Faber et al.

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
