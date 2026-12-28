# DS-307 · Glowing Eye Nebula (NGC 6751)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [glowing-eye-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.68.0/glowing-eye-nebula-hubble-layers.zip) (3 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

HST GO 7501, visit 03, WFPC2/PC.

**651 × 726 px** at 0.045532″ per pixel. North lies 124° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F502N | `hst_7501_03_wfpc2_pc_f502n_u4js03_drz.fits` | 1998-04-21 | 600.000 | 0.04553 | 1,334 |
| F555W | `hst_7501_03_wfpc2_pc_f555w_u4js03_drz.fits` | 1998-04-21 | 200.000 | 0.04553 | 963 |
| F658N | `hst_7501_03_wfpc2_pc_f658n_u4js03_drz.fits` | 1998-04-21 | 1000.000 | 0.04554 | 3,738 |

## Rendering and coverage

The 704 × 842 px reference footprint extends beyond the planetary camera chip. The crop retains the main shell, the central star and the southern outlier. The left edge lies close to the faint outer gas. Field stars indicate a small residual offset of F502N against F555W, corrected by (+1.34, +0.08) output pixels before sampling.

F502N ([O III]) maps principally to cyan-blue and F658N ([N II]) to orange-red. F555W contributes broadband structure and bright stellar cores. Colour varies with the relative brightness of these bands. Fine grain, scattered masked samples and residual colour fringes can remain in the WFPC2 data.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

6,021 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 651 × 726 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo0012a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_307_367_370.py 307 --export
```

[Published reference opo0012a](https://esahubble.org/images/opo0012a/) • NASA, ESA and the Hubble Heritage Team (STScI/AURA)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
