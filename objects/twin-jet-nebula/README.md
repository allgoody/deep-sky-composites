# DS-290 · Twin Jet Nebula (M2-9)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [twin-jet-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.72.0/twin-jet-nebula-hubble-layers.zip) (11 MB). 7 grayscale layers, 14 masks, measured-only control, source checksums and processing notes.

HST WFPC2/PC GO 6502, visit 02.

**1084 × 906 px** at 0.04553″ per pixel. North lies 92.9° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-7-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F487N | `hst_6502_02_wfpc2_pc_f487n_u42i02_drz.fits` | 1997-08-07 | 800.000 | 0.04553 | 14,532 |
| F502N | `hst_6502_02_wfpc2_pc_f502n_u42i02_drz.fits` | 1997-08-07 | 1000.000 | 0.04553 | 14,843 |
| F547M | `hst_6502_02_wfpc2_pc_f547m_u42i02_drz.fits` | 1997-08-07 | 40.000 | 0.04553 | 19,680 |
| F631N | `hst_6502_02_wfpc2_pc_f631n_u42i02_drz.fits` | 1997-08-07 | 1200.000 | 0.04554 | 7,858 |
| F656N | `hst_6502_02_wfpc2_pc_f656n_u42i02_drz.fits` | 1997-08-07 | 1240.000 | 0.04554 | 22,450 |
| F658N | `hst_6502_02_wfpc2_pc_f658n_u42i02_drz.fits` | 1997-08-07 | 1240.000 | 0.04554 | 9,708 |
| F673N | `hst_6502_02_wfpc2_pc_f673n_u42i02_drz.fits` | 1997-08-07 | 900.000 | 0.04554 | 1,375 |

## Rendering and coverage

The expanding lobes are shown as observed on 7 August 1997. All seven filters come from the same WFPC2 visit. The comparison also uses a STIS clear measurement. The available STIS images are from 2002. The single-epoch rendering therefore has different stellar profiles, faint shell structure and colour. The full view uses planetary-camera sampling with a shared framing translation of (−4, −10) px and additional subpixel corrections, except for F673N which also needed (+1.31, +3.10) px. There is a detector join toward the far right where fine detail is less reliable.

F673N, F658N and F631N carry warm emission, with H-alpha, H-beta and [O III] providing the cooler tones. H-alpha and [N II] fine structure is enhanced. Compact peaks common to F547M and F631N strengthen the stars. Corrections for isolated hits in the short F547M exposure use the F631N compact-source response as a check. Other filters use cross-band and local contrast tests. The low-weight borders of narrow detector gaps are also excluded. White in rejected-{band}.png marks exclusions. Some grain remains near the faint ends of the lobes.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

57,306 locations lack one or more bands, including 103 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1084 × 906 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1518a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_290_338_364.py 290 --export
```

[Published reference heic1518a](https://esahubble.org/images/heic1518a/) • ESA/Hubble & NASA. Acknowledgement to Judy Schmidt.

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
