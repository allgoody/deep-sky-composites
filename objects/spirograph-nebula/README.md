# DS-337 · Spirograph Nebula (IC 418)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [spirograph-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/spirograph-nebula-hubble-layers.zip) (1 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

HST GO 11122, visit 02, WFPC2/PC.

**465 × 495 px** at 0.04553″ per pixel. North lies 42.8° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F502N | `hst_11122_02_wfpc2_pc_f502n_ua0102_drz.fits` | 2007-09-09 | 1200.000 | 0.04553 | 31 |
| F656N | `hst_11122_02_wfpc2_pc_f656n_ua0102_drz.fits` | 2007-09-09 | 260.000 | 0.04554 | 7 |
| F658N | `hst_11122_02_wfpc2_pc_f658n_ua0102_drz.fits` | 2007-09-09 | 320.000 | 0.04554 | 9 |

## Rendering and coverage

The comparison image lists [O III], H-alpha and [N II]. The primary GO 8773 visit uses F555W in place of H-alpha and has a long saturation trail across the centre. This rendering instead uses the three narrow bands observed in GO 11122. The observation epoch differs from the reference. Registration retained the catalogue orientation with north 42.8° left of vertical and moved the projected field by (−10.9, −13.7) output pixels for composition. The reference guided framing only. Stellar saturation leaves small holes in the very centre, shown in the support maps. F502N maps principally to blue, F656N to green and F658N to red.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

35 locations lack one or more bands, including 5 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 465 × 495 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/supplement/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo0028a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_298_337.py 337 --export
```

[Published reference opo0028a](https://esahubble.org/images/opo0028a/) • NASA/ESA and The Hubble Heritage Team (STScI/AURA)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
