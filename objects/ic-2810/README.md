# DS-344 · IC 2810

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ic-2810-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.77.0/ic-2810-hubble-layers.zip) (69 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC GO 10592 visit 37.

**3324 × 3324 px** at 0.05″ per pixel. North lies 63.1525° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F435W | `hst_10592_37_acs_wfc_f435w_j9cv37_drc.fits` | 2005-11-20 | 1260.000 | 0.05000 | 2,296 |
| F814W | `hst_10592_37_acs_wfc_f814w_j9cv37_drc.fits` | 2005-11-20 | 720.000 | 0.05000 | 23,569 |

## Rendering and coverage

The output follows native ACS/WFC sampling. Field angle and centre were refined with 177 compact matches to the release. A separate check between the two ACS bands found median offsets under 0.13 px along either axis from 123 compact matches.

The recipe subtracts empirical sky levels by detector quadrant with soft transitions. Sharp isolated peaks are screened using local contrast and the other filter, with extra screening in the F814W interchip strip where a single exposure can leave cosmic rays. The white areas in `masks/rejected-*.png` show those exclusions. Some compact sources and faint residual detector hits can be ambiguous. Selection details and thresholds appear in the script.

F435W drives blue, F814W drives red and both contribute to green. Colour gain varies smoothly with the F814W signal. Faint tidal material extends from the upper galaxy. The display retains texture in both galaxies, with a warmer outer halo around the smaller system.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

25,849 locations lack one or more bands, including 16 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3324 × 3324 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0810ce.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_306_314_344.py 344 --export
```

[Published reference heic0810ce](https://esahubble.org/images/heic0810ce/) • NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University)

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
