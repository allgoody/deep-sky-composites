# DS-400 · Arches Cluster

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [arches-cluster-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.82.0/arches-cluster-hubble-layers.zip) (9 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes.

**1028 × 856 px** · 16-bit RGB · Hubble WFC3/IR · 0.12825″ per pixel

The master is `hubble/out/hubble-3-filters.png`. The [ESA/Hubble comparison](https://esahubble.org/images/potw1521a/) appears at right in `pair.jpg` and supplies no image data to the reduction.

## Field notes

This field combines GO 11671 medium-band observations from 9 and 13 August 2010. The blue, green and red channels correspond to F127M, F139M and F153M. A nonlinear intensity stretch brings out the crowded stellar core. The cutout avoids the low-weight field boundaries and the detector blemish near the bottom of the full mosaic. Some bright stars retain diffraction spikes and saturated cores. Every pixel has measurements in all three passbands.

## Input products

MAST archive products were verified by SHA-256 against the retained recovery records. Exposure times come from the FITS headers. The table gives compact-source matches from the registration fit.

| Filter | Archive product | UTC date | Seconds | Matches | Unsupported or rejected px |
| --- | --- | --- | ---: | ---: | ---: |
| F127M | [hst_11671_04_wfc3_ir_f127m_ib4104_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11671_04_wfc3_ir_f127m_ib4104_drz.fits) | 2010-08-13 | 7190.79 | 495 | 0 |
| F139M | [hst_11671_04_wfc3_ir_f139m_ib4104_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11671_04_wfc3_ir_f139m_ib4104_drz.fits) | 2010-08-13 | 3492.33 | 571 | 0 |
| F153M | [hst_11671_01_wfc3_ir_f153m_ib4101_drz.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_11671_01_wfc3_ir_f153m_ib4101_drz.fits) | 2010-08-09 | 7359.48 | anchor | 0 |

## Coverage and processing

The recipe aligns calibrated science images by WCS with exposure-weighted resampling and checks residual source positions. It records registration fits, any applied corrections, display levels and source hashes in `registration.json`, `levels.json` and `inputs.json`. The nonlinear display layers and RGB colours are unsuitable for photometry.

All filters contribute valid samples at 100.0000% of the primary field. The cutout includes 0 incomplete or rejected positions. No pixels lack all filters. White in `*-unsupported.png` marks low weight (≤0.02 times median positive weight) or excluded measurements. The display uses the remaining observations and local same-band interpolation where possible. `measured-only.png` blacks out every incomplete or rejected pixel and matches the master elsewhere. The control, masks and 16-bit grayscale layers are 1028 × 856 px. See `image-dimensions.csv` for hashes and dimensions.

## Reproduce

Restore the exact products in `hubble/src-images/` using the recovery ledgers. Keep supplemental products in the `supplement/` subdirectory. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/potw1521a.jpg) as `official.jpg`. From the lab root run the following with the composites Python environment active.

```powershell
python -I tools/combine_week3_358_400_403.py 400 --stage --force --prepare --render --export
```

Hubble science observations courtesy of NASA/ESA via MAST at STScI. [Comparison potw1521a](https://esahubble.org/images/potw1521a/) • NASA & ESA
