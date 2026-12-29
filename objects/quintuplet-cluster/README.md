# DS-299 · Quintuplet Cluster

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [quintuplet-cluster-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.84.0/quintuplet-cluster-hubble-layers.zip) (3 MB). 5 grayscale layers, 5 masks, measured-only control, source checksums and processing notes.

**590 × 594 px** at 0.12825″ per pixel. The 16-bit RGB master is `hubble/out/hubble-5-filters.png`.

## Rendering and coverage

The star field combines three WFC3/IR filters from GO 11671 in August 2010 with two narrow bands from nine pairs of NICMOS Camera 3 mosaics in GO 11120 from 2008. The 1999 reference uses different filters and sampling. The comparison covers the same approximate field. The multi-epoch composite cannot be used to measure motion or variability.

The three WFC3 products have positive weight across the field. Each NICMOS mosaic is aligned against projected F153M stellar structure with a two-dimensional correlation search. Offsets and scores appear in processing.json. Only samples with positive time and sample counts are retained. The source bit 1024 is permitted as identified by NQUAL11 in the science headers. All other quality bits are excluded. Bilinear weights must sum to more than 0.47 over accepted input samples. Mosaic overlaps use time weighting. NICMOS is resampled from approximately 0.203 arcseconds per pixel to the 0.12825 arcsecond WFC3 grid.

F127M and F153M set the blue to red contrast, with F139M supplying green. F190N adds continuum warmth. Red also highlights diffuse Paschen-alpha excess from a smoothed F187N minus 0.91 times F190N difference. The scale comes from median count-rate ratios at bright stars. This brings out the Pistol Nebula shell in the lower left. Stellar and mosaic residuals can remain. This is a display difference with no absolute line calibration.

Bilinear registration uses calibrated science data with quality masks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display uses normalized Gaussian interpolation over small gaps. The measured-only control matches the master except at 1,867 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F127M | `hst_11671_05_wfc3_ir_f127m_ib4105_drz.fits` | 2010-08-10 | 7190.786 |
| F139M | `hst_11671_05_wfc3_ir_f139m_ib4105_drz.fits` | 2010-08-10 | 3492.327 |
| F153M | `hst_11671_02_wfc3_ir_f153m_ib4102_drz.fits` | 2010-08-16 | 7359.478 |
| F190N | `supplement/na131f030_mos.fits` | 2008-04-07 | 191.833 |
| F187N | `supplement/na131f040_mos.fits` | 2008-04-07 | 191.833 |
| F190N | `supplement/na131g030_mos.fits` | 2008-02-22 | 191.833 |
| F187N | `supplement/na131g040_mos.fits` | 2008-02-22 | 191.833 |
| F190N | `supplement/na131g050_mos.fits` | 2008-02-22 | 191.833 |
| F187N | `supplement/na131g060_mos.fits` | 2008-02-22 | 191.833 |
| F190N | `supplement/na131r010_mos.fits` | 2008-02-27 | 191.833 |
| F187N | `supplement/na131r020_mos.fits` | 2008-02-27 | 191.833 |
| F190N | `supplement/na131r030_mos.fits` | 2008-02-27 | 191.833 |
| F187N | `supplement/na131r040_mos.fits` | 2008-02-27 | 191.833 |
| F190N | `supplement/na131r050_mos.fits` | 2008-02-27 | 191.833 |
| F187N | `supplement/na131r060_mos.fits` | 2008-02-27 | 191.833 |
| F190N | `supplement/na131r070_mos.fits` | 2008-02-27 | 191.833 |
| F187N | `supplement/na131r080_mos.fits` | 2008-02-27 | 191.833 |
| F190N | `supplement/na131s010_mos.fits` | 2008-02-28 | 191.833 |
| F187N | `supplement/na131s020_mos.fits` | 2008-02-28 | 191.833 |
| F190N | `supplement/na131s030_mos.fits` | 2008-02-28 | 191.833 |
| F187N | `supplement/na131s040_mos.fits` | 2008-02-28 | 191.833 |

Data from NASA and ESA's Hubble Space Telescope, retrieved from MAST at STScI. Reference credit to Don Figer (Space Telescope Science Institute) and NASA/ESA. The [published reference](https://esahubble.org/images/opo9930c/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `hubble/src-images/`, preserving the supplement subdirectory where present. Save the [comparison JPEG](https://cdn.esahubble.org/archives/images/large/opo9930c.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_294_299_308.py 299 --prep --render --export
```
