# DS-335 · Terzan 5

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [terzan-5-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.76.0/terzan-5-hubble-layers.zip) (54 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

HST ACS/WFC GO 14061 visit 01.

**3735 × 1684 px** at 0.05″ per pixel. North lies 89.1° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F606W | `hst_14061_01_acs_wfc_f606w_jct201_drc.fits` | 2015-04-20 | 2037.000 | 0.05000 | 0 |
| F606W | `hst_14061_01_acs_wfc_f606w_jct201go_drc.fits` | 2015-04-20 | 50.000 | 0.05000 | see joint support |
| F814W | `hst_14061_01_acs_wfc_f814w_jct201_drc.fits` | 2015-04-20 | 1867.000 | 0.05000 | 0 |
| F814W | `hst_14061_01_acs_wfc_f814w_jct201g9_drc.fits` | 2015-04-20 | 10.000 | 0.05000 | see joint support |

## Rendering and coverage

The 2015 visit covers the same sky as the 2011 ESA/Hubble release at a different epoch and orientation of the detector. The composite uses two measured bands. F606W drives blue and F814W supplies amber, with a blended green channel. The stellar density and reddening change substantially across the field. No spatial colour equalisation was applied.

Saturation in the long integrations creates a bright streak almost the height of the field. The short F606W (50 s) and F814W (10 s) exposures from the same programme take priority in bright regions and along saturation trails. They are part of the same observing visit, so integration times are not additive. Median compact-source residuals over 1,241–1,501 matches determine small translational corrections. Each short image receives a median sky offset before blending. In `masks/short-*.png` white indicates the short exposure, black the longer product and intermediate values a blend. Even the shortest exposures show residual saturation around the brightest stars.

The first row for each repeated filter reports combined missing support. Supplementary products and their SHA-256 manifest belong in `hubble/src-images/supplement/`.

The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support. Normalized interpolation requires at least half the kernel weight from supported samples. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

All output locations have support in all filters. The measured-only control matches the master.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3735 × 1684 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1121a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_297_335_341.py 335 --export
```

[Published reference potw1121a](https://esahubble.org/images/potw1121a/) • ESA/Hubble & NASA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.
