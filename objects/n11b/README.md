# DS-298 · N11B (NGC 1763)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [n11b-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.69.0/n11b-hubble-layers.zip) (7 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST GO 6698, visit 01, WFPC2.

**1335 × 636 px** at 0.0999″ per pixel. North lies 155.4° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F502N | `hst_6698_01_wfpc2_pc_f502n_u3me01_drz.fits` | 1999-05-12 | 1200.000 | 0.04553 | 7,685 |
| F656N | `hst_6698_01_wfpc2_pc_f656n_u3me01_drz.fits` | 1999-05-12 | 1000.000 | 0.04554 | 7,369 |

## Rendering and coverage

The 0.0999″ output sampling matches the WFPC2 wide-field detectors. The archive drizzle grid samples at the finer planetary camera scale. Trimming 21 rows at top and 28 at bottom keeps the full release width while excluding triangular coverage gaps. A comparison of 44 field stars found a median offset below 0.02 px in each coordinate between the two bands.

F502N ([O III]) maps to blue and F656N (H-alpha) to red. Both contribute to green. Colour contrast highlights the ionization fronts. A sky correction of +0.00047 in F502N and +0.00108 in F656N brings the upper wedge of the planetary camera into agreement with nearby wide-field measurements, based on median differences along the two joins. A narrow, noisy strip at these seams has been excluded before interpolation. White in `masks/rejected-*.png` identifies those exclusions. Extra smoothing on the finer chip reduces the change in noise level. Some residual grain and faint diagonal detector lines can remain.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

8,338 locations lack one or more bands, including 6,716 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 1335 × 636 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0411a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_298_337.py 298 --export
```

[Published reference heic0411a](https://esahubble.org/images/heic0411a/) • NASA/ESA and the Hubble Heritage Team (AURA/STScI/HEIC)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
