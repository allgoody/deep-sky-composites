# DS-422 · CL J1226+3332

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cl-j1226-3332-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.87.0/cl-j1226-3332-hubble-layers.zip) (36 MB). 6 grayscale layers, 10 masks, measured-only control, source checksums and processing notes. Includes an [arc closeup, 800 × 700 px](auxiliary/hubble-6-filters-detail.png).

**2088 × 1698 px** at 0.065″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-6-filters.png`.

## Rendering and coverage

Each science mosaic is on the CLASH 65 mas grid. The science and weight WCS agreed within 0.1 pixel on a 5 × 5 check grid. The display is rotated so north is 12.010° right of vertical. Registration uses the CD matrix on rectified mosaics, ignoring legacy detector SIP coefficients and lookup-table references. The visual reference is an infrared-only three-band cutout. The ACS observations show a thin bluish arc to the left of the cluster centre. A longer arc below it appears strongest in the infrared. The crop avoids a bright star clipped by the original lower edge. Registration used 114 matched peaks from F606W.

We use bilinear sampling with finite input pixels and positive weights. We estimate the local noise from relative weight and the faint side of each intensity distribution. Compact positive outliers are excluded if other filters show little nearby signal and the sample is above 25 times the background noise, or above 10 times that noise at low weight. The code also tests local sharpness. Within eight pixels of lost ACS coverage we exclude low-weight samples under 24% of the typical weight, or under 42% near a sharp peak with weak IR support. White in rejected masks records the exclusions. Low-signal pixels receive more smoothing than bright compact sources.

The display uses per-filter asinh stretches. WFC3 infrared dominates red. Blue includes the shortest ACS exposures and green combines visible and infrared signals. CL J1226 uses additional infrared flux in all display channels for the faint arc. For MACS J0329 a faint green background patch in F814W is softened by reducing colour saturation at low signal. Positive colour contrasts and local sharpness are gently enhanced. Within the display only, small gaps use neighbouring samples and broader gaps use measured structure in the closest supported passband, scaled by the local colour ratio. The masks and measured-only control exclude such estimates. Saturated stars, diffraction spikes and small residuals at detector boundaries are visible. See the registration residuals and detector coordinates in processing.json.

The additional arc detail is an unscaled 800 × 700 px cutout from (495, 470), measured from the top left of the master. Its file is hubble-6-filters-detail.png.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 24,105 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope. The [CLASH project](https://archive.stsci.edu/prepds/clash/) deposited these High-Level Science Products at MAST. The six science mosaics and their matching weight maps use the 65 mas grid. See [Postman et al. (2012)](https://doi.org/10.1088/0067-0049/199/2/25) for the survey.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F435W | `hlsp_clash_hst_acs_clj1226_f435w_v1_drz.fits` | 4372.0 |
| F606W | `hlsp_clash_hst_acs_clj1226_f606w_v1_drz.fits` | 32000.0 |
| F814W | `hlsp_clash_hst_acs_clj1226_f814w_v1_drz.fits` | 44720.0 |
| F105W | `hlsp_clash_hst_wfc3ir_clj1226_f105w_v1_drz.fits` | 2814.67 |
| F125W | `hlsp_clash_hst_wfc3ir_clj1226_f125w_v1_drz.fits` | 2514.67 |
| F160W | `hlsp_clash_hst_wfc3ir_clj1226_f160w_v1_drz.fits` | 5129.34 |

The right side of `pair.jpg` shows the [comparison view](https://commons.wikimedia.org/wiki/File:ClG_J1226%2B3332_color_cutout_hlsp_clash_hst_wfc3ir_clj1226_f160w_f125w_f105w_v1_drz_sci.jpg). Credit to Hubble Legacy Archive and CLASH, WFC3/IR colour cutout via Wikimedia Commons. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifest in `hubble/src-images/`, along with the [visual comparison](https://upload.wikimedia.org/wikipedia/commons/9/92/ClG_J1226%2B3332_color_cutout_hlsp_clash_hst_wfc3ir_clj1226_f160w_f125w_f105w_v1_drz_sci.jpg) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_421_422_427.py 422 --prep --render --export
```

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
