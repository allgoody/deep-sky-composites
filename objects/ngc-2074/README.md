# DS-373 · NGC 2074

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-2074-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.81.0/ngc-2074-hubble-layers.zip) (105 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes the [3,300 × 3,256 px wider NGC 2074 field](auxiliary/hubble-4-filters-context.png) and a support mask for its WFPC2 footprint.

**3236 × 1580 px** · 16-bit RGB · Hubble WFPC2 · 0.04554″ per pixel

The master is `hubble/out/hubble-4-filters.png`. The comparison panel places our composite on the left. The [ESA/Hubble reference](https://esahubble.org/images/heic0816a/) supplies no image data to the reduction.

## Field notes

The landscape shows the dark pillars and ionized ridges in the lower half of the field. The composition uses [O III] in blue, Hα in green and [S II] in red. F606W contributes stellar detail. Local contrast, colour blending and highlight compression bring out the filaments. Star cores and detector boundaries remain visible.

The supporting field `hubble-4-filters-context.png` is 3300 × 3256 px. Its black upper-right cutout follows the missing WFPC2 footprint. The white area of `context-support.png` marks positions measured in all four filters. The primary is an exact crop of columns 32–3267 and rows 1650–3229, starting at zero. The archive drizzle grid samples the planetary camera at about 0.04554″. The wide-field chips sample the sky at roughly 0.1″, so their effective resolution is lower.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | Seconds | Matches | Unsupported px | Excluded px |
| --- | --- | ---: | ---: | ---: | ---: |
| F502N | [hst_11807_01_wfpc2_pc_f502n_ub5o01_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11807_01_wfpc2_pc_f502n_ub5o01_drz.fits) | 1800.00 | 1186 | 8 | 0 |
| F606W | [hst_11807_01_wfpc2_pc_f606w_ub5o01_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11807_01_wfpc2_pc_f606w_ub5o01_drz.fits) | 180.00 | 1137 | 220 | 0 |
| F656N | [hst_11807_01_wfpc2_pc_f656n_ub5o01_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11807_01_wfpc2_pc_f656n_ub5o01_drz.fits) | 1500.00 | anchor | 13 | 0 |
| F673N | [hst_11807_01_wfpc2_pc_f673n_ub5o01_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11807_01_wfpc2_pc_f673n_ub5o01_drz.fits) | 2400.00 | 1262 | 29 | 0 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. Local smoothing is strongest on faint features. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 99.9956% of the primary field. Of 224 incomplete or rejected positions, 6 lack exposure support in every filter. White in `*-unsupported.png` marks normalized weights at or below 0.02. The display uses local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 3236 × 1580 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0816a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_373_381_386.py 373 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison heic0816a](https://esahubble.org/images/heic0816a/) • NASA, ESA and M. Livio (STScI)
