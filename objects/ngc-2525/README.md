# DS-357 · NGC 2525

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-2525-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.84.0/ngc-2525-hubble-layers.zip) (142 MB). 4 grayscale layers, 15 masks, measured-only control, source checksums and processing notes.

**3604 × 3852 px** · 16-bit RGB · Hubble WFC3/UVIS and WFC3/IR · 0.03962″ per pixel

The master is `hubble/out/hubble-4-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/heic2018b/) appears at right in `pair.jpg` and supplies no image data to the reduction.

## Field notes

This field includes the supernova near the lower-left edge. The main optical F350LP, F555W and F814W exposures span February and March 2018. Their chip gaps intersect the nucleus. Three additional GO 15145 products from visits A6 and AA were registered and scaled using the sky in the overlap, followed by two GO 16239 exposures in F555W and F814W wherever those gaps still intersect. The masks labelled alt and 91 mark the contribution of the alternate visits. Measured F555W and F814W supply a brightness estimate where F350LP lacks support. A feathered F160W contribution warms the inner dust lanes within the September 2018 infrared footprint. This colour stretch uses F555W for blue, F350LP and F814W for green, and F814W and F160W for red.

The supernova changed brightness across epochs. Its optical core is saturated and the vertical charge bleed was masked and locally smoothed from surrounding same-filter samples. The bleed masks identify 1,355 F350LP samples, 703 F555W samples and 281 F814W samples excluded from the control. Before outlier screening, the additional visits closed all gaps in F555W and F814W. The smaller F160W footprint accounts for most of the blank perimeter in the control. The composite cannot establish a single-epoch flux or colour for this source.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives the number of sources used for registration.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F350LP | [hst_15145_a1_wfc3_uvis_f350lp_idgga1_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15145_a1_wfc3_uvis_f350lp_idgga1_drc.fits) | 2018-02-14 | 1071.00 | 1760 | 3,711 |
| F555W | [hst_15145_a3_wfc3_uvis_f555w_idgga3_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15145_a3_wfc3_uvis_f555w_idgga3_drc.fits) | 2018-02-21 | 876.00 | 1451 | 20,057 |
| F814W | [hst_15145_a5_wfc3_uvis_f814w_idgga5_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15145_a5_wfc3_uvis_f814w_idgga5_drc.fits) | 2018-03-04 | 876.00 | anchor | 25,344 |
| F160W | [hst_15145_ab_wfc3_ir_f160w_idggab_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15145_ab_wfc3_ir_f160w_idggab_drz.fits) | 2018-09-11 | 1005.87 | 360 | 3,138,786 |
| F555W-alt | [hst_15145_a6_wfc3_uvis_f555w_idgga6_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15145_a6_wfc3_uvis_f555w_idgga6_drc.fits) | 2018-03-12 | 930.00 | 1371 | see merged mask |
| F814W-alt | [hst_15145_aa_wfc3_uvis_f814w_idggaa_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15145_aa_wfc3_uvis_f814w_idggaa_drc.fits) | 2018-05-15 | 930.00 | 1992 | see merged mask |
| F350LP-alt | [hst_15145_aa_wfc3_uvis_f350lp_idggaa_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15145_aa_wfc3_uvis_f350lp_idggaa_drc.fits) | 2018-05-15 | 1173.00 | 1690 | see merged mask |
| F555W-91 | [hst_16239_91_wfc3_uvis_f555w_ieec91_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_16239_91_wfc3_uvis_f555w_ieec91_drc.fits) | 2020-12-30 | 710.00 | 1075 | see merged mask |
| F814W-91 | [hst_16239_91_wfc3_uvis_f814w_ieec91_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_16239_91_wfc3_uvis_f814w_ieec91_drc.fits) | 2020-12-30 | 780.00 | 1664 | see merged mask |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 77.1266% of the primary field. The cutout includes 3,175,419 incomplete or rejected positions. 0 pixels lack all filters after masking. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 3604 × 3852 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic2018b.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_351_357_360.py 357 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison heic2018b](https://esahubble.org/images/heic2018b/) • ESA/Hubble & NASA, A. Riess and the SH0ES team Acknowledgment: Mahdi Zamani
