# DS-340 · SMC N81

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [smc-n81-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/smc-n81-hubble-layers.zip) (4 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST WFPC2/PC GO 6535, visit 02.

**720 × 724 px** at 0.04553″ per pixel. North lies 8.1° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-4-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F487N | `hst_6535_02_wfpc2_pc_f487n_u3yo02_drz.fits` | 1997-09-04 | 1272.000 | 0.04553 | 0 |
| F502N | `hst_6535_02_wfpc2_pc_f502n_u3yo02_drz.fits` | 1997-09-04 | 984.000 | 0.04553 | 0 |
| F547M | `hst_6535_02_wfpc2_pc_f547m_u3yo02_drz.fits` | 1997-09-04 | 34.400 | 0.04553 | 0 |
| F656N | `hst_6535_02_wfpc2_pc_f656n_u3yo02_drz.fits` | 1997-09-04 | 1280.000 | 0.04554 | 0 |

## Rendering and coverage

The view uses the native planetary camera scale. It trims seven pixels at the top and left and four on the right, removing detector-edge artifacts while retaining the whole central group. Relative shifts (stored in processing.json) of up to about six pixels register the legacy drizzled products using common stars and nebular structure. A few stellar profiles in F487N show a secondary peak, so colour offsets may remain on the smallest scales.

The comparison uses ultraviolet, H-alpha and H-beta. This all-visible palette draws red from H-alpha, yellow and orange from [O III] and H-beta, and stellar highlights from F547M. Separate channel compression preserves the dark filaments near the centre. The ultraviolet flux of the comparison cannot be recovered from these bands.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

All output locations have support in all filters. The measured-only control matches the master.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 720 × 724 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo9825a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_304_316_340.py 340 --export
```

[Published reference opo9825a](https://esahubble.org/images/opo9825a/) • Mohammad Heydari-Malayeri (Paris Observatory, France), NASA / ESA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
