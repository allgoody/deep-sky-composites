# DS-368 · CGCG 436-030

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cgcg-436-030-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.83.0/cgcg-436-030-hubble-layers.zip) (79 MB). 4 grayscale layers, 9 masks, measured-only control, source checksums and processing notes.

**2948 × 2948 px** · 16-bit RGB · Hubble ACS/WFC and WFC3/IR · 0.05″ per pixel

The master is `hubble/out/hubble-4-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/heic0810bg/) appears at right in `pair.jpg` and supplies no image data to the reduction.

## Field notes

ACS F435W and F814W define the field and the main colour contrast. WFC3/IR F110W and F132N contribute to red and luminance within their smaller footprint. The central diffraction spikes are real telescope features. Saturation and detector bloom limit the star's central detail. The display suppresses isolated single-band positive spikes, softens the bloom, and subtracts a left-side ACS pedestal measured in opposing sky regions. A curved residual in F435W is corrected by a median cross-section measured in 128-row segments, with its affected area in F435W-streak.png. One position at (81, 150) fails all four masks after outlier rejection, with local same-band smoothing in the display. The ACS-only outer field has no IR support and is black in the control.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F435W | [hst_10592_06_acs_wfc_f435w_j9cv06_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10592_06_acs_wfc_f435w_j9cv06_drc.fits) | 2005-08-26 | 840.00 | 180 | 83,685 |
| F814W | [hst_10592_06_acs_wfc_f814w_j9cv06_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10592_06_acs_wfc_f814w_j9cv06_drc.fits) | 2005-08-26 | 720.00 | anchor | 28,506 |
| F110W | [hst_14095_11_wfc3_ir_f110w_icvz11_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_14095_11_wfc3_ir_f110w_icvz11_drz.fits) | 2016-06-10 | 298.46 | 155 | 2,332,020 |
| F132N | [hst_14095_11_wfc3_ir_f132n_icvz11_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_14095_11_wfc3_ir_f132n_icvz11_drz.fits) | 2016-06-10 | 1002.17 | 45 | 2,340,363 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 71.9439% of the primary field. The cutout includes 2,438,273 incomplete or rejected positions. 1 pixels lack all filters after masking. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 2948 × 2948 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products, including the 2004 ACS pair for HL Tauri, in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic0810bg.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_368_376_404.py 368 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison heic0810bg](https://esahubble.org/images/heic0810bg/) • NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University)
