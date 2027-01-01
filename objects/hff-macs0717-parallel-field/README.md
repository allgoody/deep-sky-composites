# DS-488 · HFF MACS J0717.5+3745 parallel field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hff-macs0717-parallel-field-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.94.0/hff-macs0717-parallel-field-hubble-layers.zip) (44 MB). 10 grayscale layers, 13 masks, measured-only control, source checksums and processing notes. Includes a [1,085 × 822 px native detail](auxiliary/hubble-7-filters-detail.png). Includes a [760 × 606 px optical spiral view](auxiliary/hubble-3-filters-spiral.png).

**1940 × 1940 px** at 0.06″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-7-filters.png`.

## Rendering and coverage

This parallel field matches the lower third panel from the left of the NASA HFF montage. Its alignment was checked with 182 F814W peaks. The main view combines epoch 2 ACS and epoch 1 WFC3/IR science, retaining the release framing. The upper spiral continues beyond the infrared footprint. An independent optical view (hubble-3-filters-spiral.png) shows it in full from F435W, F606W and F814W. This 760 × 606 view starts at (936, −258) relative to the main image on the same grid. All three bands have measured support throughout that view. Separate layers and masks begin with spiral-. The separate measured-only-spiral.png control is identical to this fully supported view. The main image excludes ACS saturation bleed along a narrow diagonal trace through the central star. The trace follows the lost detector columns and diverges from the diffraction spike. Samples of more than one electron per second along that trace and nearby pixels within three pixels of them are marked in rejection masks. Infrared support remains. Atmospheric-looking halos and diffraction from the bright star remain visible.

The rectified ACS and WFC3/IR science and weight mosaics share a 60 mas grid. The direction of north is 34.918° left of vertical. The recipe checks a 5 × 5 grid of WCS coordinates against F435W, ignoring legacy detector SIP coefficients on TAN products. The recipe accounts for small grid offsets with one TAN-to-TAN transform per filter, checked at 25 grid positions to 0.002 pixel. It bilinearly samples calibrated data with finite measurements and positive weights.

The display uses median sky subtraction, asinh stretches and weight-dependent smoothing. Infrared dominates red, visible and infrared contribute to green, and the shorter ACS bands dominate blue. The recipe tests for isolated, sharp outliers above 25 times the noise without support from other filters, or ten times the noise at low weight. Near gaps it excludes low-weight ACS edge samples and detector trails near sharp excesses. The rejection masks mark these samples in white. Residual noise, diffraction and small colour artifacts can remain near bright stars and detector boundaries.

For display, small gaps use normalized neighbouring samples. Larger gaps use the nearest available passband with a local colour adjustment. The unscaled detail (hubble-7-filters-detail.png) covers 1085 × 822 pixels from (48, 976), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 7,019 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope and are available through [HST Frontier Fields](https://archive.stsci.edu/prepds/frontier/) at MAST.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F435W | `hlsp_frontier_hst_acs-60mas-selfcal_macs0717-hffpar_f435w_v1.0-epoch2_drz.fits` | 70636.0 |
| F606W | `hlsp_frontier_hst_acs-60mas-selfcal_macs0717-hffpar_f606w_v1.0-epoch2_drz.fits` | 39816.0 |
| F814W | `hlsp_frontier_hst_acs-60mas-selfcal_macs0717-hffpar_f814w_v1.0-epoch2_drz.fits` | 109750.0 |
| F105W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_macs0717-hffpar_f105w_v1.0-epoch1_drz.fits` | 67340.964864 |
| F125W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_macs0717-hffpar_f125w_v1.0-epoch1_drz.fits` | 35179.28357399999 |
| F140W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_macs0717-hffpar_f140w_v1.0-epoch1_drz.fits` | 27558.73352499999 |
| F160W | `hlsp_frontier_hst_wfc3-60mas-bkgdcor_macs0717-hffpar_f160w_v1.0-epoch1_drz.fits` | 64246.82813499998 |

The right side of `pair.jpg` shows the [comparison view](https://science.nasa.gov/asset/hubble/hubble-space-telescope-frontier-fields-and-parallels/). Credit to NASA, ESA, STScI and the HFF team. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://assets.science.nasa.gov/content/dam/science/missions/hubble/releases/2017/05/STScI-01EVVBF16B1M6T8XJGKDMGJ6R5.tif/jcr:content/renditions/Full%20Res.png) as `official.jpg`. For DS-488 use the NASA montage panel at zero-based (2454, 1376), size 1196 × 1196. For DS-488 and DS-500 convert the reference PNG to JPEG with OpenCV at quality 98. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_481_488_500.py 488 --prep --render --export
```

## Licence of this image

This image uses [Frontier Fields](https://archive.stsci.edu/prepds/frontier/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; HST Frontier Fields team, PI J. Lotz; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
