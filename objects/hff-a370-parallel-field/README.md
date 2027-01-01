# DS-469 · HFF Abell 370 parallel field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hff-a370-parallel-field-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.93.0/hff-a370-parallel-field-hubble-layers.zip) (51 MB). 7 grayscale layers, 9 masks, measured-only control, source checksums and processing notes. Includes a [1,176 × 875 px native deep-field detail](auxiliary/hubble-7-filters-detail.png).

**2056 × 2305 px** at 0.06″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-7-filters.png`.

## Rendering and coverage

This is the offset parallel pointing of the Abell 370 Hubble Frontier Fields observations. The visual comparison uses ESA/Hubble heic1711b, registered using 211 F814W peaks and independently checked against 72 F435W sources. The full 4112 × 4610 release area corresponds to 2056 × 2305 pixels on the HFF 60 mas grid. This composite combines epoch 2 ACS optical mosaics with epoch 1 WFC3/IR mosaics. Time-variable or moving sources may show colour shifts. The seven-band display gives the F140W and F160W mosaics the largest red contributions, with F814W leading green and F606W leading blue. A gentle contrast adjustment on scales of three to six pixels separates spiral structure while compressing bright cores.

The rectified ACS and WFC3/IR science and weight mosaics share a 60 mas grid. The direction of north is 27.900° right of vertical. The recipe checks a 5 × 5 grid of WCS coordinates against F435W, ignoring legacy detector SIP coefficients on TAN products. All science and weight maps agree within 0.1 pixel. The recipe bilinearly samples calibrated data with finite measurements and positive weights.

The display uses median sky subtraction, asinh stretches and weight-dependent smoothing. Infrared dominates red, visible and infrared contribute to green, and the shorter ACS bands dominate blue. The recipe tests for isolated, sharp outliers above 25 times the noise without support from other filters, or ten times the noise at low weight. Near gaps it excludes low-weight ACS edge samples and detector trails near sharp excesses. The rejection masks mark these samples in white. Residual noise, diffraction and small colour artifacts can remain near bright stars and detector boundaries.

For display, small gaps use normalized neighbouring samples. Larger gaps use the nearest available passband with a local colour adjustment. The unscaled detail (hubble-7-filters-detail.png) covers 1176 × 875 pixels from (188, 66), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 5,661 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope and are available through [HST Frontier Fields](https://archive.stsci.edu/prepds/frontier/) at MAST.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F435W | `hlsp_frontier_hst_acs-60mas-selfcal_abell370-hffpar_f435w_v1.0-epoch2_drz.fits` | 45747.0 |
| F606W | `hlsp_frontier_hst_acs-60mas-selfcal_abell370-hffpar_f606w_v1.0-epoch2_drz.fits` | 24990.0 |
| F814W | `hlsp_frontier_hst_acs-60mas-selfcal_abell370-hffpar_f814w_v1.0-epoch2_drz.fits` | 105462.0 |
| F105W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_abell370-hffpar_f105w_v1.0-epoch1_drz.fits` | 72952.71193599999 |
| F125W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_abell370-hffpar_f125w_v1.0-epoch1_drz.fits` | 34879.289256 |
| F140W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_abell370-hffpar_f140w_v1.0-epoch1_drz.fits` | 28058.73536 |
| F160W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_abell370-hffpar_f160w_v1.0-epoch1_drz.fits` | 79773.26583199999 |

The right side of `pair.jpg` shows the [comparison view](https://esahubble.org/images/heic1711b/). Credit to NASA, ESA/Hubble, HST Frontier Fields, heic1711b. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://cdn.esahubble.org/archives/images/large/heic1711b.jpg) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_457_463_469.py 469 --prep --render --export
```

## Licence of this image

This image uses [Frontier Fields](https://archive.stsci.edu/prepds/frontier/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; HST Frontier Fields team, PI J. Lotz; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
