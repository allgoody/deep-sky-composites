# DS-355 · Ghost Head Nebula · NGC 2080

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ghost-head-nebula-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.64.0/ghost-head-nebula-hubble-layers.zip) (21 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

Hubble GO 8247 • WFPC2 visit 02

**1462 × 1462 px** at 0.04553″ per pixel. North is +147° clockwise from up. The full-resolution 16-bit RGB master is `hubble/out/hubble-3-filters.png`.

## Inputs

Calibrated MAST products, checked against `hubble/src-images/inputs-sha256.json`. Exposure times below use the FITS XPOSURE or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Unsupported px |
| --- | --- | --- | ---: | ---: |
| F487N | `hst_8247_02_wfpc2_pc_f487n_u5bv02_drz.fits` | 2000-03-28 | 1040.000 | 0 |
| F502N | `hst_8247_02_wfpc2_pc_f502n_u5bv02_drz.fits` | 2000-03-28 | 1200.000 | 1 |
| F656N | `hst_8247_02_wfpc2_pc_f656n_u5bv02_drz.fits` | 2000-03-28 | 1040.000 | 1 |

## Rendering and coverage

F487N Hβ blue, F502N [O III] green, F656N Hα red. The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing, local contrast and highlight compression. The coloured result and display layers are unsuitable for photometry.

The two bright knots lie in a wide-field pointing. The HAP file name and output grid identify PC, but the observation header identifies the WF2 target. The FITS CTX at the centre selects SCI 2 from the constituent WFPC2 exposures. The displayed scale follows the finer HAP drizzle grid. Actual WF2 sampling is approximately 0.1″. A narrow edge trim excludes corner defects. Local contrast is restored around A1 and A2 after highlight compression.

A single location lacks F502N and F656N support. The display interpolates each from nearby samples in its own filter. The measured-only control blacks out this pixel and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1462 × 1462 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0114a.jpg) there as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_321_334_355.py 355 --export
```

[Published reference heic0114a](https://esahubble.org/images/heic0114a/) • ESA, NASA & Mohammad Heydari-Malayeri (Observatoire de Paris, France)

The reference is used only for the visual comparison at right in `pair.jpg`. It supplies no image data to the master, layers or control.
