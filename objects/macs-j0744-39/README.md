# DS-445 · MACS J0744+39

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j0744-39-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.92.0/macs-j0744-39-hubble-layers.zip) (33 MB). 6 grayscale layers, 9 masks, measured-only control, source checksums and processing notes. Includes a [910 × 845 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

**1911 × 1716 px** at 0.05″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-6-filters.png`.

## Rendering and coverage

MACS J0744+39. The six filters use HAP visit mosaics from GO 12067 and an earlier F814W observation from GO 9722. The detail view shows the cluster members and arc candidates to the left of the foreground star. Infrared coverage is reduced near an edge-on galaxy at the upper right. Detector boundaries use the same local tests for weakly supported sharp excesses as in the MACS J0429−02 recipe. The bright foreground star shows diffraction spikes from multiple orientations.

All three fields use the 0.05″ ACS grid scale. North is up and east is left. WFC3/IR and any 65 mas CLASH inputs are resampled at the output grid, preserving their lower intrinsic resolution. We use the rectified TAN WCS to project onto the common grid. The recipe checks a 7 × 7 grid of locations and estimates a small correction to scale, rotation and displacement relative to the first F606W visit from compact peaks with robust outlier rejection. It applies the final transform in one bilinear sampling pass to the original arrays. Only finite science pixels with positive weights throughout the footprint are accepted.

We subtract each visit’s median background and compensate for pixel area and relative PHOTFLAM within each filter. Overlaps use relative weight and inverse variance. Where two visits exist, the recipe excludes sharp positive outliers when the other viewing angle shows much less signal. Near detector boundaries the cleaner ACS visit takes priority over samples with less than 65% relative weight if the alternate exceeds 72%. In CLASH F435W, sharp low-weight peaks with little F606W or infrared signal are flagged as likely detector artifacts. The combined filter also rejects sharp high-significance outliers lacking nearby support from any other filter. Low-weight ACS detector edges are excluded at less than 24% of typical weight or near sharp peaks at less than 42% weight with weak infrared support. Processing records contain the visit-level exclusion counts and measured registration offsets.

Blue combines the shorter-wavelength ACS filters. WFC3/IR dominates red and a mix of both instruments supplies green. The display smooths low-signal areas before the asinh stretch and applies mild local contrast enhancement. For display only, small gaps use normalized neighbouring pixels. Broader gaps use available measurements from the closest supported passband and local colour ratios where available. White in rejected masks identifies exclusions after visit combination. Detector boundaries, stellar diffraction and residual noise remain possible. Observations from different epochs may show colour shifts around stars.

The unscaled detail (hubble-6-filters-detail.png) covers 910 × 845 pixels from (425, 302), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 34,736 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope. The [CLASH survey](https://archive.stsci.edu/prepds/clash/) and Hubble Advanced Products are available from MAST at STScI. See [Postman et al. (2012)](https://doi.org/10.1088/0067-0049/199/2/25) for survey context.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F606W | `hst_12067_b5_acs_wfc_f606w_jbf2b5_drc.fits` | 1032.0 |
| F606W | `hst_12067_a0_acs_wfc_f606w_jbf2a0_drc.fits` | 1032.0 |
| F105W | `hst_12067_a4_wfc3_ir_f105w_ibf2a4_drz.fits` | 1508.801514 |
| F105W | `hst_12067_b6_wfc3_ir_f105w_ibf2b6_drz.fits` | 1305.868591 |
| F125W | `hst_12067_b1_wfc3_ir_f125w_ibf2b1_drz.fits` | 1508.801514 |
| F125W | `hst_12067_b8_wfc3_ir_f125w_ibf2b8_drz.fits` | 1005.867676 |
| F160W | `hst_12067_a9_wfc3_ir_f160w_ibf2a9_drz.fits` | 1508.801514 |
| F160W | `hst_12067_b8_wfc3_ir_f160w_ibf2b8_drz.fits` | 1508.801514 |
| F435W | `hst_12067_b5_acs_wfc_f435w_jbf2b5_drc.fits` | 985.0 |
| F435W | `hst_12067_a3_acs_wfc_f435w_jbf2a3_drc.fits` | 1032.0 |
| F814W | `hst_9722_06_acs_wfc_f814w_j8qu06_drc.fits` | 4560.0 |

The right side of `pair.jpg` shows the [comparison view](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/HST/color&width=2100&height=2100&fov=0.0379166667&projection=TAN&coordsys=icrs&ra=116.2118322&dec=39.4642694&format=jpg). Credit to CDS HiPS HST colour survey, NASA/ESA Hubble. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/HST/color&width=2100&height=2100&fov=0.0379166667&projection=TAN&coordsys=icrs&ra=116.2118322&dec=39.4642694&format=jpg) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_434_439_445.py 445 --prep --render --export
```
