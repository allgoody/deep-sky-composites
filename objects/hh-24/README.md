# DS-358 · HH 24

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hh-24-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.82.0/hh-24-hubble-layers.zip) (26 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

**1796 × 1988 px** · 16-bit RGB · Hubble WFPC2 and WFC3/IR · 0.045549″ per pixel

The master is `hubble/out/hubble-3-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/heic1526a/) appears at right in `pair.jpg` and supplies no image data to the reduction.

## Field notes

The prominent jet follows [Fe II] in F164N. The F164N product from GO 13485, observed on 18 February 2014, covers the entire cutout. Its internal key F164N-2015 refers to the reference publication year. The 2016 observation from GO 14344 was checked separately for registration. It is excluded from the RGB image and layers because the knots can move between epochs.

F160W supplies broadband near-infrared structure where available. F814W supplies optical contrast and cooler colours. Their influence tapers over 116 and 96 pixels respectively at the boundaries of coverage. In the upper left, only F164N covers the full extent. This region uses a blue display tint for the measured narrowband intensity. The image combines several dates. At the 0.045549″ output sampling of the WFPC2 grid, the WFC3 infrared images retain their coarser native resolution of about 0.128″. Only 15 candidate matches were available in F814W, with a fitted median residual of 0.69 output pixels. Small residual colour fringes can remain.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F814W | [hst_9160_33_wfpc2_pc_f814w_u6fc33_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_9160_33_wfpc2_pc_f814w_u6fc33_drz.fits) | 2001-08-04 | 1000.00 | 15 | 955,451 |
| F160W | [hst_11548_9u_wfc3_ir_f160w_ib0l9u_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11548_9u_wfc3_ir_f160w_ib0l9u_drz.fits) | 2009-10-13 | 2496.17 | anchor | 417,421 |
| F164N | [hst_13485_03_wfc3_ir_f164n_ic9o03_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13485_03_wfc3_ir_f164n_ic9o03_drz.fits) | 2014-02-18 | 5395.40 | 95 | 0 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 71.0755% of the primary field. The cutout includes 1,032,734 incomplete or rejected positions. No pixels lack all filters. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 1796 × 1988 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1526a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_358_400_403.py 358 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison heic1526a](https://esahubble.org/images/heic1526a/) • ESA/Hubble & NASA, D. Padgett (GSFC), T. Megeath (University of Toledo), and B. Reipurth (University of Hawaii)
