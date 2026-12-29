# DS-311 · Tau 042021

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [tau-042021-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.85.0/tau-042021-webb-layers.zip) (2 MB). 7 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

**666 × 666 px** at 0.03063″ per pixel. The 16-bit RGB master is `webb/out/webb-7-filters.png`.

## Rendering and coverage

The matched comparison is the stand-alone Tau 042021 panel of the [two-object release](https://esawebb.org/images/potm2603a/). The additional reference-both.jpg shows the context, credited to ESA/Webb, NASA & CSA, ESA/Hubble, ALMA (ESO/NAOJ/NRAO), G. Duchêne and M. Villenave. The master covers only Tau 042021.

Hubble ACS exposures in GO 12514 from December 2011 resolve the blue jet. Webb NIRCam and MIRI exposures in GO 2562 from January 2023 trace the disc and dusty outflows. The broad infrared bands have coarser sampling than the 0.03063 arcsecond grid. The ACS lobes require approximately (−10, −3) pixels of input offset to match Webb. Background galaxies instead give about (0, −2) pixels. These offsets are blended over an elliptical transition outside the disc and jet to account for relative motion between epochs. F770W and F1280W use horizontal refinements of 2.2 and 2.5 pixels from the disc peaks. Jet knots can evolve and the result is unsuitable for astrometry.

A sharp F606W residual near (443, 311) reaches 14 electrons per second and has no F814W counterpart. Positive samples above 0.267 within ten pixels are rejected. MIRI gradients are estimated from median sky tiles outside a 248 px radius. Signal-dependent smoothing and colour curves separate the optical jet, near-infrared faces of the disc and longer-wavelength red emission. Low-level colour noise and minor offsets remain.

Bilinear registration uses calibrated science data with quality masks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display may use local estimation over small gaps. The measured-only control matches the master except at 36 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| F200W | `jw02562-o001_t001_nircam_clear-f200w_i2d.fits` | 2023-01-23 | 1288.412 |
| F444W | `jw02562-o001_t001_nircam_clear-f444w_i2d.fits` | 2023-01-23 | 1288.412 |
| F770W | `jw02562-o002_t001_miri_f770w-brightsky_i2d.fits` | 2023-01-23 | 1052.180 |
| F1280W | `jw02562-o002_t001_miri_f1280w-brightsky_i2d.fits` | 2023-01-23 | 1284.076 |
| F2100W | `jw02562-o002_t001_miri_f2100w-brightsky_i2d.fits` | 2023-01-23 | 1325.608 |
| F606W | `supplement/hst_12514_06_acs_wfc_f606w_jbpj06_drc.fits` | 2011-12-10 | 1300.000 |
| F814W | `supplement/hst_12514_06_acs_wfc_f814w_jbpj06_drc.fits` | 2011-12-10 | 840.000 |

Data from Hubble and the NASA/ESA/CSA James Webb Space Telescope, retrieved from MAST at STScI. Reference credit to ESA/Webb, NASA & CSA, ESA/Hubble, G. Duchêne. The [published reference](https://esawebb.org/images/potm2603c/) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `webb/src-images/`, preserving the supplement subdirectory where present. Save the [comparison image](https://cdn.esawebb.org/archives/images/large/potm2603c.jpg) there as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_288_311_320.py 311 --prep --render --export
```
