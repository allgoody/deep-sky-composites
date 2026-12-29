# DS-403 · NGC 3921

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-3921-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.82.0/ngc-3921-hubble-layers.zip) (83 MB). 5 grayscale layers, 11 masks, measured-only control, source checksums and processing notes.

**3360 × 2760 px** · 16-bit RGB · Hubble WFPC2, WFC3/UVIS and WFC3/IR · 0.04554″ per pixel

The master is `hubble/out/hubble-5-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/potw1537a/) appears at right in `pair.jpg` and supplies no image data to the reduction.

## Field notes

The field uses WFPC2 F555W and F814W, with F336W, F438W and F110W from WFC3. The supplementary WFC3 images extend the WFPC2 footprint, including the missing detector quadrant. The 0.04554″ rendering grid preserves the planetary-camera sampling. Wide-field WFPC2 and WFC3/IR data retain their coarser native resolution. The upper and lower margins have been trimmed relative to the public field to preserve measured support across the frame.

The visible and ultraviolet passbands carry the blue knots and dust detail. F110W supplies the warm outer light and measurements beneath two overlapping internal reflections. The two UVIS images show the same reflections near the lower-left side of the galaxy. The white areas in their reflection masks mark the excluded ellipses. Single-band positive spikes, predominantly in the low-exposure strips, and extreme negative excursions were also masked before smoothing. The four outlier masks show those exclusions separately. The five unsupported masks include all exclusions per band. Only filters with valid data contribute raw measurements. Nearby same-band samples substitute for isolated invalid samples. In larger gaps, colour and brightness rely on the remaining passbands. Fine speckling and changes in resolution persist near footprint boundaries. Some bright stars on the right have broad near-infrared halos around compact optical images.

All pixels have exposure coverage before masking. The measured-only control applies the stricter requirement of valid support in all five bands. That removes substantial areas of the outer field as well as the masked reflection regions.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F336W | [hst_11691_01_wfc3_uvis_f336w_ib3n01_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11691_01_wfc3_uvis_f336w_ib3n01_drc.fits) | 2010-10-03 | 3450.00 | 96 | 378,342 |
| F438W | [hst_11691_01_wfc3_uvis_f438w_ib3n01_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11691_01_wfc3_uvis_f438w_ib3n01_drc.fits) | 2010-10-03 | 950.00 | 106 | 230,171 |
| F555W | [hst_5416_02_wfpc2_pc_f555w_u2ef02_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_5416_02_wfpc2_pc_f555w_u2ef02_drz.fits) | 1994-09-28 | 2430.00 | 218 | 3,532,462 |
| F814W | [hst_5416_02_wfpc2_pc_f814w_u2ef02_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_5416_02_wfpc2_pc_f814w_u2ef02_drz.fits) | 1994-09-28 | 1830.00 | anchor | 3,533,427 |
| F110W | [hst_11691_01_wfc3_ir_f110w_ib3n01_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11691_01_wfc3_ir_f110w_ib3n01_drz.fits) | 2010-10-03 | 1567.61 | 122 | 1,500,434 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 44.8260% of the primary field. The cutout includes 5,116,616 incomplete or rejected positions. 438 pixels lack all filters after masking. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 3360 × 2760 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1537a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_358_400_403.py 403 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison potw1537a](https://esahubble.org/images/potw1537a/) • ESA/Hubble & NASA Acknowledgement: Judy Schmidt ( geckzilla.com )
