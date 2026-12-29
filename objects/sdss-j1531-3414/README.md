# DS-381 · SDSS J1531+3414

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [sdss-j1531-3414-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.81.0/sdss-j1531-3414-hubble-layers.zip) (83 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

**3408 × 2336 px** · 16-bit RGB · Hubble WFC3/UVIS and WFC3/IR · 0.03962″ per pixel

The master is `hubble/out/hubble-4-filters.png`. The comparison panel places our composite on the left. The [ESA/Hubble reference](https://esahubble.org/images/heic1414a/) supplies no image data to the reduction.

## Field notes

The image frames the central galaxy pair, knots and surrounding lensing arcs. F390W and F606W carry the blue and cyan signal. F814W and the coarser F160W infrared image help separate the warm galaxies. Broad-band luminance and a nonlinear stretch keep the cores and thin arcs visible. The lower part of the frame has a noisier band where the UVIS coverage falls. Some colour noise persists around faint sources.

GO 13003 visit 35 supplied all four passbands. The F160W product came from the supplementary ledger. Its sky sampling is coarser than UVIS. Registration retains UVIS sampling without adding infrared resolution.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | Seconds | Matches | Unsupported px | Excluded px |
| --- | --- | ---: | ---: | ---: | ---: |
| F390W | [hst_13003_35_wfc3_uvis_f390w_ic2i35_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13003_35_wfc3_uvis_f390w_ic2i35_drc.fits) | 2256.00 | 146 | 0 | 2,150 |
| F606W | [hst_13003_35_wfc3_uvis_f606w_ic2i35_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13003_35_wfc3_uvis_f606w_ic2i35_drc.fits) | 1440.00 | anchor | 0 | 804 |
| F814W | [hst_13003_35_wfc3_uvis_f814w_ic2i35_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13003_35_wfc3_uvis_f814w_ic2i35_drc.fits) | 1964.00 | 258 | 0 | 1,062 |
| F160W | [hst_13003_35_wfc3_ir_f160w_ic2i35_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13003_35_wfc3_ir_f160w_ic2i35_drz.fits) | 911.75 | 179 | 0 | 0 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. Local smoothing is strongest on faint features. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 99.9497% of the primary field. Of 4,001 incomplete or rejected positions, 0 lack exposure support in every filter. White in `*-unsupported.png` marks normalized weights at or below 0.02. White in `*-outliers.png` marks excluded extreme samples, mostly single-band spikes. Some genuine compact features may meet that threshold. The display uses local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 3408 × 2336 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/heic1414a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_373_381_386.py 381 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison heic1414a](https://esahubble.org/images/heic1414a/) • Image credit: NASA , ESA/Hubble and Grant Tremblay (European Southern Observatory) Acknowledgement: M. Gladders & M. Florian (University of Chicago, USA), S. Baum, C. O'Dea & K. Cooke (Rochester Institute of Technology, USA), M. Bayliss (Harvard-Smithsonian Center for Astrophysics, USA), H. Dahle (University of Oslo, Norway), T. Davis (European Southern Observatory), J. Rigby (NASA Goddard Space Flight Center, USA), K. Sharon (University of Michigan, USA), E. Soto (The Catholic University of America, USA) and E. Wuyts (Max-Planck-Institute for Extraterrestrial Physics, Germany).
