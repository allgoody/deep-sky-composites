# DS-345 · NGC 6752

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-6752-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.74.0/ngc-6752-hubble-layers.zip) (179 MB). 2 grayscale layers, 2 masks, measured-only control, source checksums and processing notes. Includes the 3,840 × 3,347 px companion and a [476 × 465 px detail of Bedin I](auxiliary/bedin-i.png).

HST ACS/WFC GO 15096.

**4130 × 3600 px** at 0.05″ per pixel. North lies 47.2° right of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F606W | `hst_15096_24_acs_wfc_f606w_jdho24_drc.fits` | 2018-09-16 | 2585.000 | 0.05000 | 470 |
| F606W | `hst_15096_38_acs_wfc_f606w_jdho38_drc.fits` | 2018-09-18 | 2583.000 | 0.05000 | see joint support |
| F814W | `hst_15096_03_acs_wfc_f814w_jdho03_drc.fits` | 2018-09-07 | 2585.000 | 0.05000 | 2 |
| F814W | `hst_15096_12_acs_wfc_f814w_jdho12_drc.fits` | 2018-09-09 | 2585.000 | 0.05000 | see joint support |

## Rendering and coverage

This crop uses the native 0.05″ ACS grid. The reference spans 8583 × 8070 px at finer display sampling. The comparison uses a matching crop. Two supplementary visits extend the left edge of the field to include the faint background dwarf [Bedin I](https://esahubble.org/images/heic1903a/). Its reference position projects to (224, 709) on the uncropped science grid. The `bedin-i.png` detail is a direct 476 × 465 px master crop, columns 0–475 and rows 205–669. The master keeps columns 20–4149 and rows 270–3869 of the projected field, trimming detector-edge gaps. Median position differences among 1,625–1,744 compact matches per passband or added visit are under 0.15 px on each axis. The field is crowded and some stellar cores saturate in the input data. The foreground globular cluster dominates the display.

Large positive discrepancies between visits receive very low weight in overlaps to reduce displaced saturation trails. Some residual charge bleeding remains. The recipe maps F606W to blue and F814W to red, blending the passbands for green. The denoising strength drops near stars. Separate highlight compression keeps colour in the brightest sources.

For each repeated filter, the second visit receives the median differential sky correction measured on faint overlapping samples. The recipe feathers both visits over 48 px at coverage edges. The first row of each repeated filter reports combined missing support. Individual support and sky offsets appear in `processing.json`. Additional inputs and their hash manifest belong in `hubble/src-images/supplement/`.

The `hubble-2-filters-small.png` companion is an area reduction to 3840 × 3347 px.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

472 locations lack one or more bands, including 0 lacking all. Missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 4130 × 3600 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1903c.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_323_336_345.py 345 --export
```

[Published reference heic1903c](https://esahubble.org/images/heic1903c/) • ESA/Hubble, NASA, Bedin et al.

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
