# DS-323 · Abell 383

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [abell-383-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.74.0/abell-383-hubble-layers.zip) (55 MB). 6 grayscale layers, 6 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC and WFC3/IR CLASH GO 12065.

**2417 × 2380 px** at 0.05″ per pixel. North lies 0.2° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-6-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F775W | `hst_12065_b2_acs_wfc_f775w_jbeyb2_drc.fits` | 2011-01-22 | 1032.000 | 0.05000 | 3,198 |
| F775W | `hst_12065_a1_acs_wfc_f775w_jbeya1_drc.fits` | 2010-11-18 | 1010.000 | 0.05000 | see joint support |
| F814W | `hst_12065_a3_acs_wfc_f814w_jbeya3_drc.fits` | 2010-12-08 | 1060.000 | 0.05000 | 3,852 |
| F814W | `hst_12065_b5_acs_wfc_f814w_jbeyb5_drc.fits` | 2011-02-07 | 1032.000 | 0.05000 | see joint support |
| F850LP | `hst_12065_a3_acs_wfc_f850lp_jbeya3_drc.fits` | 2010-12-08 | 1032.000 | 0.05000 | 3,380 |
| F850LP | `hst_12065_b7_acs_wfc_f850lp_jbeyb7_drc.fits` | 2011-03-01 | 1076.000 | 0.05000 | see joint support |
| F110W | `hst_12065_a2_wfc3_ir_f110w_ibeya2_drz.fits` | 2010-11-19 | 1508.802 | 0.12825 | 212,298 |
| F125W | `hst_12065_b1_wfc3_ir_f125w_ibeyb1_drz.fits` | 2011-01-05 | 1508.802 | 0.12825 | 654,400 |
| F160W | `hst_12065_a4_wfc3_ir_f160w_ibeya4_drz.fits` | 2010-12-08 | 1508.802 | 0.12825 | 125,671 |
| F160W | `hst_12065_b8_wfc3_ir_f160w_ibeyb8_drz.fits` | 2011-03-01 | 1508.802 | 0.12825 | see joint support |

## Rendering and coverage

The aperture covers the entire 2417 × 2380 release field, including the bright star and lens arcs. The WFC3/IR inputs retain their 0.12825″ resolution on the finer ACS grid. Robust median shifts from 63–118 compact-source matches align the passbands to F814W. The optical filters set the blue end and the infrared filters set the warm end. The overlapping HST detector gaps intersect the arcs. Additional visits at different orientations substantially improve the coverage and suppress single-visit outliers.

The recipe suppresses high discrepancies between same-filter ACS visits and weights available contributors by coverage and filter. Each measured layer fades over the final 36 pixels approaching unsupported areas. Where long-wave data are absent the optical composite carries the display. Changes in contributor count can shift the local colour. B7 F850LP shows extra diffuse light near the left edge, so a clipped comparison with A3 gives A3 priority where confirmed. A faint blue patch remains near the left edge at mid-height and may be residual scattered light. Treat it as uncertain. Multiple orientations of diffraction spikes remain at the upper right.

For each repeated filter, the second visit receives the median differential sky correction measured on faint overlapping samples. The recipe feathers both visits over 48 px at coverage edges. The first row of each repeated filter reports combined missing support. Individual support and sky offsets appear in `processing.json`. Additional inputs and their hash manifest belong in `hubble/src-images/supplement/`.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

737,249 locations lack one or more bands, including 0 lacking all. The display uses available measurements only. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 2417 × 2380 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1106a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_323_336_345.py 323 --export
```

[Published reference heic1106a](https://esahubble.org/images/heic1106a/) • NASA, ESA, J. Richard (CRAL) and J.-P. Kneib (LAM). Acknowledgement to Marc Postman (STScI).

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
