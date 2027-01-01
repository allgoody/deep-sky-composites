# DS-342 · Dobashi 4173 · SSTc2d J033038.2+303212

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [dobashi-4173-young-star-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.75.0/dobashi-4173-young-star-hubble-layers.zip) (186 MB). 2 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Pan-STARRS1 r and i from STScI support the ACS chip gap. Includes the 3,786 × 3,840 px companion and a [2,450 × 1,760 px Hubble-only detail](auxiliary/hubble-2-filters-detail.png).

HST ACS/WFC GO 12514 visit 54, with Pan-STARRS1 r and i in the chip gap.

**3852 × 3907 px** at 0.05″ per pixel. North lies 100° left of vertical. The full-resolution 16-bit RGB master is `hubble/out/hubble-2-filters.png`.

## Inputs

Calibrated MAST products, checked against the local SHA-256 manifests in the input directories. Exposure times below use the FITS EFFEXPTM or TEXPTIME field.

| Filter | Product | UTC date | Seconds | Input arcsec/px | Unsupported px |
| --- | --- | --- | ---: | ---: | ---: |
| F606W | `hst_12514_54_acs_wfc_f606w_jbpj54_drc.fits` | 2012-07-28 | 1320.000 | 0.05000 | 227,126 |
| F814W | `hst_12514_54_acs_wfc_f814w_jbpj54_drc.fits` | 2012-07-28 | 840.000 | 0.05000 | 209,512 |

## Rendering and coverage

The output keeps columns 148–3999 and rows 140–4046 of the projected field. F606W drives blue and F814W supplies amber with a blended green channel. A residual similarity transform from 39 matched compact sources aligns F606W to F814W after WCS projection. The fit is less certain away from the sparse stars. Bright cores remain saturated and the changing background makes faint colour gradients uncertain.

The ACS detector gap spans about 50 pixels through the dark cloud. Only the gap receives survey data. Pan-STARRS1 r and i stacks supply lower-resolution estimates in the F606W and F814W display channels respectively. The 0.25″ sampling and coarser ground-based resolution leave softer texture in this narrow strip. `masks/PS1-r.png` and `masks/PS1-i.png` identify the contributing survey pixels on the output grid in white. The two F-filter masks record HST support alone. The 189,690 locations without either HST measurement include the gap. After accounting for the survey, 15 locations lack any direct measurement. The support control is a mask of the finished render. Neighbouring tone and smoothing kernels can span the gap edges. The detail in `hubble-2-filters-detail.png` is a 2450 × 1760 px master crop below the gap, covering columns 250–2699 and rows 2020–3779, with no survey contribution.

The recipe reverses the survey asinh encoding with BSOFTEN and BOFFSET, projects through both WCS solutions, then fits the diffuse overlap after clipping bright sources. A linear response, sky offsets estimated on both edges and a small fraction of the observed fine-scale signal map that survey to the HST display. The fit and hashes are in `processing.json`. Restore the two `rings.v3.skycell.1942.069.stk.*.unconv.fits` inputs and checksum manifest under `hubble/src-images/supplement/`. Credit to the [Pan-STARRS1 Surveys and PS1 public science archive](https://panstarrs.stsci.edu/), STScI and the PS1 Science Consortium.

The `hubble-2-filters-small.png` companion is an area reduction to 3786 × 3840 px.

A local median and a cross-filter comparison flag isolated bright excursions. The test can also flag real, unusually coloured compact objects. The recipe projects SCI through the FITS WCS onto a common tangent plane. Finite pixels with positive WHT carry support when they cover at least half the interpolation kernel.

White in `masks/rejected-*.png` marks excluded measurements. The display uses per-filter asinh stretches, colour mixing and highlight compression. The coloured result and display layers are unsuitable for photometry.

246,948 locations lack one or more bands, including 189,690 lacking all. The gap uses the survey data described above. Other missing samples use Gaussian-weighted interpolation from nearby measurements in the same filter for display. The support control blacks out every incomplete location and matches the master elsewhere.

Within `hubble/out/` the `layers/` directory holds grayscale 16-bit display layers compressed with z/(1+z) after the initial stretch, and `masks/` holds per-filter support maps with white indicating support. Both sets and `measured-only.png` are 3852 × 3907 px. `processing.json` records source hashes and crop geometry. `image-dimensions.csv` lists dimensions and hashes for all rendered images.

## Reproduce

Restore the exact products and checksums from the recovery records into `hubble/src-images/` and save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1434a.jpg) in `hubble/src-images/` as `official.jpg`. From the lab root with the composites environment active run

```powershell
python -I tools/combine_week3_310_328_342.py 342 --export
```

[Comparison source potw1434a](https://esahubble.org/images/potw1434a/) • ESA/Hubble & NASA

The reference appears at right in `pair.jpg`. It supplies no image data to the master, layers or control.

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Pan-STARRS1 Surveys, from MAST/STScI; NASA/ESA Hubble Space Telescope, from MAST/STScI. Processing: Mind Margins.
