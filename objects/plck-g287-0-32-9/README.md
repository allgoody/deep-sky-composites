# DS-506 · PLCK G287.0+32.9

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [plck-g287-0-32-9-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.95.0/plck-g287-0-32-9-hubble-layers.zip) (54 MB). 10 grayscale layers, 15 masks, measured-only control, source checksums and processing notes. Includes a [1,385 × 930 px native detail](auxiliary/hubble-7-filters-detail.png). Includes a [738 × 748 px optical arc view](auxiliary/hubble-3-filters-arc.png).

**2340 × 1964 px** at 0.06″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-7-filters.png`.

## Rendering and coverage

The comparison uses the RELICS v1 ACS and WFC3/IR colour mosaic on the same grid, cropped and rotated to fit the common infrared footprint. The seven calibrated passbands supply the colour. Peak matching against F814W checks residual offsets. Each mosaic has its own supplemental weight map.
The ACS F606W and F814W detector bleed near the lower foreground star is defined by a narrow trace through samples brighter than three electrons per second and neighbours within two pixels. Its small offset from the diffraction spike is visible in the original RELICS image. The reduction keeps the stellar core and true diffraction. Small colour residuals near the star remain possible. At upper right an arc borders the incomplete WFC3 edge. An independent optical composite (hubble-3-filters-arc.png) covers 738 × 748 pixels from (1795, 80), extending 193 pixels past the main frame. All three ACS passbands have measured support throughout. The corresponding layers and masks use the arc- prefix. The measured-only-arc.png control is identical to this fully measured image.

The rectified ACS and WFC3/IR science and weight mosaics share a 60 mas grid. The direction of north is 30.824° right of vertical. The recipe checks a 5 × 5 grid of WCS coordinates against F435W, ignoring legacy detector SIP coefficients on TAN products. The recipe accounts for small grid offsets with one TAN-to-TAN transform per filter, checked at 25 grid positions to 0.002 pixel. It bilinearly samples calibrated data with finite measurements and positive weights.

The display uses median sky subtraction, asinh stretches and weight-dependent smoothing. Infrared dominates red, visible and infrared contribute to green, and the shorter ACS bands dominate blue. The recipe tests for isolated, sharp outliers above 25 times the noise without support from other filters, or ten times the noise at low weight. Near gaps it excludes low-weight ACS edge samples and detector trails near sharp excesses. The rejection masks mark these samples in white. Residual noise, diffraction and small colour artifacts can remain near bright stars and detector boundaries.

For display, small gaps use normalized neighbouring samples. Larger gaps use the nearest available passband with a local colour adjustment. The unscaled detail (hubble-7-filters-detail.png) covers 1385 × 930 pixels from (527, 450), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 33,373 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope and are available through [RELICS](https://archive.stsci.edu/prepds/relics/) at MAST.

Inputs and [HST programme credits](https://www.stsci.edu/ftp/presto/ops/program-lists/HST-TAC.html) checked on 2026-12-30. HST programmes 14096 (PI Dan Coe), 14165 (PI Stella Seitz). Processing by Mind Margins.

| Band | Science file | Exposure seconds | Programme | Start date UTC |
|---|---|---:|---|---|
| F435W | `hlsp_relics_hst_acs-60mas_plckg287p32_f435w_v1_drc.fits` | 2125.0 | 14096 | 2017-02-21 |
| F606W | `hlsp_relics_hst_acs-60mas_plckg287p32_f606w_v1_drc.fits` | 2320.0 | 14165 | 2016-08-03 |
| F814W | `hlsp_relics_hst_acs-60mas_plckg287p32_f814w_v1_drc.fits` | 4680.0 | 14165 | 2016-08-03 |
| F105W | `hlsp_relics_hst_wfc3ir-60mas_plckg287p32_f105w_v1_drz.fits` | 1361.740296 | 14096 | 2017-02-21 |
| F125W | `hlsp_relics_hst_wfc3ir-60mas_plckg287p32_f125w_v1_drz.fits` | 711.743532 | 14096 | 2017-02-21 |
| F140W | `hlsp_relics_hst_wfc3ir-60mas_plckg287p32_f140w_v1_drz.fits` | 711.7435309999998 | 14096 | 2017-02-21 |
| F160W | `hlsp_relics_hst_wfc3ir-60mas_plckg287p32_f160w_v1_drz.fits` | 1961.745422 | 14096 | 2017-02-21 |

The right side of `pair.jpg` shows the [comparison view](https://archive.stsci.edu/hlsps/relics/plckg287p32/color_images/). Credit to NASA/ESA HST and the RELICS team, ACS and WFC3/IR colour composite v1. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

The central galaxy group around (1219, 915) is the focus of the native detail. Hold at up to 3510 px wide and limit brief pushes to 4680 px wide.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://archive.stsci.edu/hlsps/relics/plckg287p32/color_images/hlsp_relics_hst_acs-wfc3ir_plckg287p32_multi_v1_color.png) as `official.jpg`. Convert the reference PNG to JPEG with OpenCV at quality 98. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_506_513.py 506 --prep --render --export
```

## Licence of this image

This image uses [RELICS](https://archive.stsci.edu/hlsp/relics) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; RELICS team (doi:10.17909/T9SP45); MAST/STScI, CC BY 4.0. Processing: Mind Margins.
