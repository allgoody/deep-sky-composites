# DS-386 · MCG+12-02-001

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [mcg-12-02-001-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.81.0/mcg-12-02-001-hubble-layers.zip) (132 MB). 5 grayscale layers, 11 masks, measured-only control, source checksums and processing notes.

**3424 × 3264 px** · 16-bit RGB · Hubble ACS/WFC and WFC3/UVIS · 0.03962″ per pixel

The master is `hubble/out/hubble-5-filters.png`. The comparison panel places our composite on the left. The [ESA/Hubble reference](https://esahubble.org/images/heic0810bm/) supplies no image data to the reduction.

## Field notes

This rendering combines the original ACS F435W and F814W data from GO 10592 with F275W, F555W and F665N from GO 15649. The ultraviolet and blue data trace compact knots. The red channel blends F814W and F555W with a small F665N contribution. Weak extended emission uses a warm balance. Some stellar spikes, saturation trails and noise in the faint outskirts remain visible. F275W had 13 matched sources for registration. The reference uses only the older ACS pair.

A broad F435W amplifier offset measured in the upper and lower sky strips is corrected by subtracting 0.00205 in input units to the left of x = 1655 − 0.041y, tapering across 14 pixels. A separate narrow diagonal trail runs along y = floor(1233 − 0.306x) on the uncropped grid. Its median cross-section was measured against the two flanking sky strips and subtracted at offsets from −6 to +6 px. White in `masks/F435W-trail.png` marks the corrected strip. These are additive corrections to measurements. Their values are recorded in `levels.json`. Both versions retain those corrections.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | Seconds | Matches | Unsupported px | Excluded px |
| --- | --- | ---: | ---: | ---: | ---: |
| F275W | [hst_15649_03_wfc3_uvis_f275w_idy403_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15649_03_wfc3_uvis_f275w_idy403_drc.fits) | 2220.00 | 13 | 6 | 29,287 |
| F435W | [hst_10592_03_acs_wfc_f435w_j9cv03_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10592_03_acs_wfc_f435w_j9cv03_drc.fits) | 1500.00 | 187 | 0 | 24,460 |
| F555W | [hst_15649_03_wfc3_uvis_f555w_idy403_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15649_03_wfc3_uvis_f555w_idy403_drc.fits) | 1590.00 | 252 | 9 | 5,030 |
| F665N | [hst_15649_03_wfc3_uvis_f665n_idy403_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15649_03_wfc3_uvis_f665n_idy403_drc.fits) | 1590.00 | 85 | 6 | 10,668 |
| F814W | [hst_10592_03_acs_wfc_f814w_j9cv03_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10592_03_acs_wfc_f814w_j9cv03_drc.fits) | 880.00 | anchor | 68 | 16,998 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. Local smoothing is strongest on faint features. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 99.2337% of the primary field. Of 85,646 incomplete or rejected positions, 0 lack exposure support in every filter. White in `*-unsupported.png` marks normalized weights at or below 0.02. White in `*-outliers.png` marks excluded extreme samples, mostly single-band spikes. Some genuine compact features may meet that threshold. The display uses local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 3424 × 3264 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0810bm.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_373_381_386.py 386 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison heic0810bm](https://esahubble.org/images/heic0810bm/) • NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University)
