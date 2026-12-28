# DS-316 · NGC 6326

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-6326-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/ngc-6326-hubble-layers.zip) (3 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

HST WFPC2/PC GO 7501, visit 14.

**690 × 601 px** at 0.04553″ per pixel. North lies 15.8° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F502N | `hst_7501_14_wfpc2_pc_f502n_u4js14_drz.fits` | 1998-04-27 | 360.000 | 0.04553 | 4,499 |
| F555W | `hst_7501_14_wfpc2_pc_f555w_u4js14_drz.fits` | 1998-04-27 | 260.000 | 0.04553 | 735 |
| F658N | `hst_7501_14_wfpc2_pc_f658n_u4js14_drz.fits` | 1998-04-27 | 1400.000 | 0.04554 | 28 |

## Rendering and coverage

The full 690 × 601 px view uses the native planetary camera scale. Stellar positions set the field translation (+11.5, −56) pixels for F555W. Cross-correlation on the central star and compact knots identified a further +1.85 pixel shift in F502N and (−0.4, −0.32) in F658N.

F502N ([O III]) contributes primarily blue, F555W green and F658N ([N II]) red. Adaptive smoothing reduces noise in the faint outer gas. The stretch keeps bright knots and stellar cores visible. Some mottling remains at low surface brightness.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

5,258 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 690 × 601 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1010a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_304_316_340.py 316 --export
```

[Published reference potw1010a](https://esahubble.org/images/potw1010a/) • ESA/Hubble and NASA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
