# DS-439 · MACS J0647+70

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j0647-70-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.92.0/macs-j0647-70-hubble-layers.zip) (36 MB). 6 grayscale layers, 13 masks, measured-only control, source checksums and processing notes. Includes a [911 × 802 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

**1933 × 1851 px** at 0.05″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-6-filters.png`.

## Rendering and coverage

MACS J0647+70. F435W uses a CLASH 65 mas mosaic and its matching weight map. The remaining filters use HAP visit mosaics from GO 12101 and earlier F814W visits from GO 10793 and GO 10493. The original GO 9722 exposure showed large variations in sky level and was not used. The visual reference is an ESA/Hubble release of the wider field. This rendering makes no identification of specific high-redshift candidates. Diffraction across the lower left changes direction with telescope roll. The recipe subtracts a robust cubic surface fitted to medians on a 14 × 14 sky grid for F435W and F606W. Low-weight F435W edges receive extra checks for isolated bright hits. For F606W, F814W, F105W and F160W the recipe omits the affected tracks when the other visit can supply a measurement. The roll masks mark where a measurement remains after this selection. Faint residual stellar diffraction is visible near the field edges. The two F125W observations share a diffraction pattern. The display uses the adjacent F105W and F160W bands with local colour adjustment in that region, flagged in rejected-F125W. The measured-only control excludes positions lacking clean support.

All three fields use the 0.05″ ACS grid scale. North is up and east is left. WFC3/IR and any 65 mas CLASH inputs are resampled at the output grid, preserving their lower intrinsic resolution. We use the rectified TAN WCS to project onto the common grid. The recipe checks a 7 × 7 grid of locations and estimates a small correction to scale, rotation and displacement relative to the first F606W visit from compact peaks with robust outlier rejection. It applies the final transform in one bilinear sampling pass to the original arrays. Only finite science pixels with positive weights throughout the footprint are accepted.

We subtract each visit’s median background and compensate for pixel area and relative PHOTFLAM within each filter. Overlaps use relative weight and inverse variance. Where two visits exist, the recipe excludes sharp positive outliers when the other viewing angle shows much less signal. Near detector boundaries the cleaner ACS visit takes priority over samples with less than 65% relative weight if the alternate exceeds 72%. In CLASH F435W, sharp low-weight peaks with little F606W or infrared signal are flagged as likely detector artifacts. The combined filter also rejects sharp high-significance outliers lacking nearby support from any other filter. Low-weight ACS detector edges are excluded at less than 24% of typical weight or near sharp peaks at less than 42% weight with weak infrared support. Processing records contain the visit-level exclusion counts and measured registration offsets.

Blue combines the shorter-wavelength ACS filters. WFC3/IR dominates red and a mix of both instruments supplies green. The display smooths low-signal areas before the asinh stretch and applies mild local contrast enhancement. For display only, small gaps use normalized neighbouring pixels. Broader gaps use available measurements from the closest supported passband and local colour ratios where available. White in rejected masks identifies exclusions after visit combination. Detector boundaries, stellar diffraction and residual noise remain possible. Observations from different epochs may show colour shifts around stars.

The unscaled detail (hubble-6-filters-detail.png) covers 911 × 802 pixels from (821, 439), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 105,523 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope. The [CLASH survey](https://archive.stsci.edu/prepds/clash/) and Hubble Advanced Products are available from MAST at STScI. See [Postman et al. (2012)](https://doi.org/10.1088/0067-0049/199/2/25) for survey context.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F606W | `hst_12101_b5_acs_wfc_f606w_jbffb5_drc.fits` | 1032.0 |
| F606W | `hst_12101_a0_acs_wfc_f606w_jbffa0_drc.fits` | 1032.0 |
| F105W | `hst_12101_a4_wfc3_ir_f105w_ibffa4_drz.fits` | 1608.8018189999998 |
| F105W | `hst_12101_b6_wfc3_ir_f105w_ibffb6_drz.fits` | 1305.868591 |
| F125W | `hst_12101_b1_wfc3_ir_f125w_ibffb1_drz.fits` | 1608.8018189999998 |
| F125W | `hst_12101_b8_wfc3_ir_f125w_ibffb8_drz.fits` | 1005.867676 |
| F160W | `hst_12101_a9_wfc3_ir_f160w_ibffa9_drz.fits` | 1608.8018189999998 |
| F160W | `hst_12101_b8_wfc3_ir_f160w_ibffb8_drz.fits` | 1608.8018189999998 |
| F435W | `hlsp_clash_hst_acs_macs0647_f435w_v1_drz.fits` | 4248.0 |
| F814W | `hst_10493_03_acs_wfc_f814w_j9dd03_drc.fits` | 2584.0 |
| F814W | `hst_10793_03_acs_wfc_f814w_j9oi03_drc.fits` | 2256.0 |

The right side of `pair.jpg` shows the [comparison view](https://esahubble.org/images/heic1217c/). Credit to NASA, ESA, M. Postman and D. Coe (STScI) and the CLASH team, heic1217c. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://cdn.esahubble.org/archives/images/large/heic1217c.jpg) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_434_439_445.py 439 --prep --render --export
```

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Only the F435W band uses a CLASH mosaic. Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
