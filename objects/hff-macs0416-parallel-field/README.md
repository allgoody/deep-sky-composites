# DS-481 · HFF MACS J0416.1−2403 parallel field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hff-macs0416-parallel-field-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.94.0/hff-macs0416-parallel-field-hubble-layers.zip) (49 MB). 7 grayscale layers, 10 masks, measured-only control, source checksums and processing notes. Includes a [1,085 × 862 px native detail](auxiliary/hubble-7-filters-detail.png).

**2032 × 2269 px** at 0.06″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-7-filters.png`.

## Rendering and coverage

The parallel field follows the NASA release, matched on 223 F814W peaks. The seven bands include epoch 2 ACS optical mosaics and epoch 1 WFC3/IR mosaics. Time-variable sources may show colour shifts.

The rectified ACS and WFC3/IR science and weight mosaics share a 60 mas grid. The direction of north is 22.003° right of vertical. The recipe checks a 5 × 5 grid of WCS coordinates against F435W, ignoring legacy detector SIP coefficients on TAN products. The recipe accounts for small grid offsets with one TAN-to-TAN transform per filter, checked at 25 grid positions to 0.002 pixel. It bilinearly samples calibrated data with finite measurements and positive weights.

The display uses median sky subtraction, asinh stretches and weight-dependent smoothing. Infrared dominates red, visible and infrared contribute to green, and the shorter ACS bands dominate blue. The recipe tests for isolated, sharp outliers above 25 times the noise without support from other filters, or ten times the noise at low weight. Near gaps it excludes low-weight ACS edge samples and detector trails near sharp excesses. The rejection masks mark these samples in white. Residual noise, diffraction and small colour artifacts can remain near bright stars and detector boundaries.

For display, small gaps use normalized neighbouring samples. Larger gaps use the nearest available passband with a local colour adjustment. The unscaled detail (hubble-7-filters-detail.png) covers 1085 × 862 pixels from (434, 208), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 3,334 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope and are available through [HST Frontier Fields](https://archive.stsci.edu/prepds/frontier/) at MAST.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F435W | `hlsp_frontier_hst_acs-60mas-selfcal_macs0416-hffpar_f435w_v1.0-epoch2_drz.fits` | 45747.0 |
| F606W | `hlsp_frontier_hst_acs-60mas-selfcal_macs0416-hffpar_f606w_v1.0-epoch2_drz.fits` | 25035.0 |
| F814W | `hlsp_frontier_hst_acs-60mas-selfcal_macs0416-hffpar_f814w_v1.0-epoch2_drz.fits` | 105498.0 |
| F105W | `hlsp_frontier_hst_wfc3-60mas_macs0416-hffpar_f105w_v1.0_drz.fits` | 79912.599858 |
| F125W | `hlsp_frontier_hst_wfc3-60mas_macs0416-hffpar_f125w_v1.0_drz.fits` | 34248.257082 |
| F140W | `hlsp_frontier_hst_wfc3-60mas_macs0416-hffpar_f140w_v1.0_drz.fits` | 34248.257082 |
| F160W | `hlsp_frontier_hst_wfc3-60mas_macs0416-hffpar_f160w_v1.0_drz.fits` | 79912.599858 |

The right side of `pair.jpg` shows the [comparison view](https://science.nasa.gov/asset/hubble/hubble-frontier-field-galaxy-cluster-macs-j04161-2403-parallel/). Credit to NASA, ESA, J. Lotz (STScI) and the HFF team. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://assets.science.nasa.gov/content/dam/science/missions/hubble/releases/2015/12/STScI-01EVT1ZTPC5R22MS8MVSS2ZA2J.tif/jcr:content/renditions/4065x4538.jpg) as `official.jpg`. For DS-488 use the NASA montage panel at zero-based (2454, 1376), size 1196 × 1196. For DS-488 and DS-500 convert the reference PNG to JPEG with OpenCV at quality 98. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_481_488_500.py 481 --prep --render --export
```

## Licence of this image

This image uses [Frontier Fields](https://archive.stsci.edu/prepds/frontier/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; HST Frontier Fields team, PI J. Lotz; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
