# DS-351 · HH 1/2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hh-1-2-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.84.0/hh-1-2-hubble-layers.zip) (245 MB). 10 grayscale layers, 16 masks, measured-only control, source checksums and processing notes.

**4152 × 2928 px** · 16-bit RGB · Hubble WFC3/UVIS and WFC3/IR · 0.03962″ per pixel

The master is `hubble/out/hubble-10-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/potw2242a/) appears at right in `pair.jpg` and supplies no image data to the reduction.

## Field notes

HH 1 at upper right and HH 2 at lower left are moving shock fronts. The sharp optical structure comes from GO 13484 in August 2014, with blues from F373N, F487N and F502N and warm emission including F656N and F673N. I registered all bands to the stellar frame using two compact sources. The opposite shocks show displacements of up to about twelve pixels in January 2019. The GO 15178 F631N, F126N and F164N emission therefore contributes broad, smoothed structure, with F130N and F167N also providing infrared continuum and stellar detail. The display is a multi-epoch colour comparison and cannot measure individual knot motions. The F280N exposure was checked separately and excluded. Its large registration error differed between the two shocks.

Positive single-band events, noisy detector margins and low-weight readout defects are suppressed with local weighted smoothing. Fine details at the edges of the infrared footprint and in the chip junction are less certain. The four infrared filters cover only part of the field. At every location at least one band had nonzero exposure support before outlier removal. After clipping, 1,026 pixels lack valid values across all channels. These form 79 small groups concentrated near margins, the largest occupying 52 pixels in an 8 × 7 px box near the lower-right corner. Local smoothing in the display is excluded from the control. The narrower blue and red emission at the ends of the jets approaches the frame boundary.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives the number of sources used for registration.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F373N | [hst_13484_01_wfc3_uvis_f373n_ic9c01_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13484_01_wfc3_uvis_f373n_ic9c01_drc.fits) | 2014-08-14 | 5484.00 | 2 | 246,356 |
| F487N | [hst_13484_03_wfc3_uvis_f487n_ic9c03_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13484_03_wfc3_uvis_f487n_ic9c03_drc.fits) | 2014-08-16 | 2798.00 | 2 | 376,697 |
| F502N | [hst_13484_01_wfc3_uvis_f502n_ic9c01_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13484_01_wfc3_uvis_f502n_ic9c01_drc.fits) | 2014-08-15 | 2798.00 | 2 | 363,642 |
| F656N | [hst_13484_03_wfc3_uvis_f656n_ic9c03_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13484_03_wfc3_uvis_f656n_ic9c03_drc.fits) | 2014-08-16 | 2686.00 | anchor | 284,669 |
| F673N | [hst_13484_03_wfc3_uvis_f673n_ic9c03_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13484_03_wfc3_uvis_f673n_ic9c03_drc.fits) | 2014-08-17 | 2798.00 | 2 | 300,923 |
| F631N | [hst_15178_03_wfc3_uvis_f631n_idgz03_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15178_03_wfc3_uvis_f631n_idgz03_drc.fits) | 2019-01-20 | 1400.00 | 2 | 695,831 |
| F126N | [hst_15178_03_wfc3_ir_f126n_idgz03_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15178_03_wfc3_ir_f126n_idgz03_drz.fits) | 2019-01-20 | 2211.75 | 2 | 971,838 |
| F130N | [hst_15178_03_wfc3_ir_f130n_idgz03_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15178_03_wfc3_ir_f130n_idgz03_drz.fits) | 2019-01-20 | 1011.75 | 2 | 973,431 |
| F164N | [hst_15178_03_wfc3_ir_f164n_idgz03_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15178_03_wfc3_ir_f164n_idgz03_drz.fits) | 2019-01-20 | 1711.74 | anchor | 973,520 |
| F167N | [hst_15178_03_wfc3_ir_f167n_idgz03_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15178_03_wfc3_ir_f167n_idgz03_drz.fits) | 2019-01-20 | 1411.76 | 2 | 972,819 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 82.6388% of the primary field. The cutout includes 2,110,613 incomplete or rejected positions. 1,026 pixels lack all filters after masking. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 4152 × 2928 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw2242a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_351_357_360.py 351 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison potw2242a](https://esahubble.org/images/potw2242a/) • ESA/Hubble & NASA, B. Reipurth, B. Nisini
