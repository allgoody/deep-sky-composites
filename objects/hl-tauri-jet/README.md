# DS-376 · HL Tauri jet

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hl-tauri-jet-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.83.0/hl-tauri-jet-hubble-layers.zip) (19 MB). 2 grayscale layers, 4 masks, measured-only control, source checksums and processing notes.

**1720 × 1580 px** · 16-bit RGB · Hubble ACS/WFC · 0.05″ per pixel

The master is `hubble/out/hubble-2-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/heic1424a/) appears at right in `pair.jpg` and supplies no image data to the reduction.

## Field notes

HL Tauri is at right and XZ Tauri below centre. The jet between them is HH 150, as identified on the [annotated Hubble field](https://esahubble.org/images/heic1424b/). The [SIMBAD position](https://simbad.cfa.harvard.edu/simbad/sim-basic?Ident=HL+Tauri) is 04h 31m 38.51s, +18° 13′ 57.86″. The originally suggested potw1307a shows HH 151 on a different pointing. Here the comparison is a matched crop of heic1424a.

The 20–21 January 2004 ACS pair from GO 9863 avoids the chip gap. The broad F625W image maps to blue and F658N excess to pink. Both filters include H-alpha. This colour contrast is illustrative. Numerous cosmic rays required conservative single-band rejection against the local median and other band, with local weighted smoothing for display. Some faint residuals remain. Across the crop, 43,040 pixels fail both band masks in 6,138 separate groups. Only 56 have low weight in both source images around XZ Tauri. The other 42,984 involve outlier rejection. The largest affected group near XZ Tauri covers 140 pixels within a 24 × 14 px box at (1023, 1060), zero-based from upper left. Every affected pixel has neighbours in the 3.7 px sigma same-filter weighted kernel. The crop excludes the camera gap. Older GO 8289 WFPC2 data were inspected and excluded because the knots move between epochs.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F625W | [hst_9863_01_acs_wfc_f625w_j8mv01_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_9863_01_acs_wfc_f625w_j8mv01_drc.fits) | 2004-01-21 | 2458.00 | anchor | 374,717 |
| F658N | [hst_9863_01_acs_wfc_f658n_j8mv01_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_9863_01_acs_wfc_f658n_j8mv01_drc.fits) | 2004-01-20 | 2343.00 | 24 | 348,700 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 74.9640% of the primary field. The cutout includes 680,377 incomplete or rejected positions. 43,040 pixels lack all filters after masking. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 1720 × 1580 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products, including the 2004 ACS pair for HL Tauri, in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1424a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_368_376_404.py 376 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison heic1424a](https://esahubble.org/images/heic1424a/) • Image credit: ESA/Hubble and NASA Acknowledgement: Judy Schmidt
