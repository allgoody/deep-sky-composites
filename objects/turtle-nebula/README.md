# DS-325 · Turtle Nebula (NGC 6210)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [turtle-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/turtle-nebula-hubble-layers.zip) (5 MB). 8 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

HST WFPC2/PC GO 6792 visit 01 and GO 7501 visit 06.

**688 × 686 px** at 0.04553″ per pixel. North is up. The full-resolution 16-bit RGB master is `hubble/out/hubble-8-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F375N | `hst_6792_01_wfpc2_pc_f375n_u37b01_drz.fits` | 1997-08-06 | 460.000 | 0.04552 | 1,545 |
| F437N | `hst_6792_01_wfpc2_pc_f437n_u37b01_drz.fits` | 1997-08-06 | 2400.000 | 0.04552 | 1,539 |
| F487N | `hst_6792_01_wfpc2_pc_f487n_u37b01_drz.fits` | 1997-08-06 | 320.000 | 0.04553 | 1,520 |
| F502N | `hst_6792_01_wfpc2_pc_f502n_u37b01_drz.fits` | 1997-08-06 | 320.000 | 0.04553 | 3,461 |
| F547M | `hst_6792_01_wfpc2_pc_f547m_u37b01_drz.fits` | 1997-08-06 | 320.000 | 0.04553 | 1,644 |
| F555W | `hst_7501_06_wfpc2_pc_f555w_u4js06_drz.fits` | 1998-06-30 | 200.000 | 0.04553 | 9,725 |
| F656N | `hst_6792_01_wfpc2_pc_f656n_u37b01_drz.fits` | 1997-08-06 | 320.000 | 0.04554 | 3,678 |
| F658N | `hst_7501_06_wfpc2_pc_f658n_u4js06_drz.fits` | 1998-06-30 | 420.000 | 0.04554 | 323 |

## Rendering and coverage

The view uses the native planetary camera scale and retains the faint northern outflow knot. The projected field shifts (+24, −57) pixels to match the release framing. Residual shifts for alignment on the central star include +2.5 pixels vertically for GO 7501. Individual shifts are in processing.json. The two visits differ in epoch.

F502N ([O III]) contributes most of the blue. F658N ([N II]) and F656N (H-alpha) trace red filaments. F658N colour is attenuated in faint areas according to [O III] and H-alpha brightness. The remaining bands contribute to the star and shell colours. Saturation around the central star and narrow detector gaps affect the support maps.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

18,286 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 688 × 686 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and its `supplement/` subdirectory and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1026a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_284_309_325.py 325 --export
```

[Published reference potw1026a](https://esahubble.org/images/potw1026a/) • ESA/Hubble and NASA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
