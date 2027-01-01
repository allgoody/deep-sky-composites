# DS-427 · MACS J0329−02

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j0329-02-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.87.0/macs-j0329-02-hubble-layers.zip) (36 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Includes an [arc closeup, 790 × 635 px](auxiliary/hubble-6-filters-detail.png).

**2090 × 1800 px** at 0.065″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-6-filters.png`.

## Rendering and coverage

Each science mosaic is on the CLASH 65 mas grid. The science and weight WCS agreed within 0.1 pixel on a 5 × 5 check grid. The display is rotated so north is 25.379° left of vertical. Registration uses the CD matrix on rectified mosaics, ignoring legacy detector SIP coefficients and lookup-table references. Registration to the public NASA release used 78 F435W peaks. A small edge trim reduces missing infrared support. A narrow detector gap near the core affects several optical filters. The near-infrared observations cover this region.

We use bilinear sampling with finite input pixels and positive weights. We estimate the local noise from relative weight and the faint side of each intensity distribution. Compact positive outliers are excluded if other filters show little nearby signal and the sample is above 25 times the background noise, or above 10 times that noise at low weight. The code also tests local sharpness. Within eight pixels of lost ACS coverage we exclude low-weight samples under 24% of the typical weight, or under 42% near a sharp peak with weak IR support. White in rejected masks records the exclusions. Low-signal pixels receive more smoothing than bright compact sources.

The display uses per-filter asinh stretches. WFC3 infrared dominates red. Blue includes the shortest ACS exposures and green combines visible and infrared signals. CL J1226 uses additional infrared flux in all display channels for the faint arc. For MACS J0329 a faint green background patch in F814W is softened by reducing colour saturation at low signal. Positive colour contrasts and local sharpness are gently enhanced. Within the display only, small gaps use neighbouring samples and broader gaps use measured structure in the closest supported passband, scaled by the local colour ratio. The masks and measured-only control exclude such estimates. Saturated stars, diffraction spikes and small residuals at detector boundaries are visible. See the registration residuals and detector coordinates in processing.json.

The additional arc detail is an unscaled 790 × 635 px cutout from (1030, 90), measured from the top left of the master. Its file is hubble-6-filters-detail.png.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 24,798 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope. The [CLASH project](https://archive.stsci.edu/prepds/clash/) deposited these High-Level Science Products at MAST. The six science mosaics and their matching weight maps use the 65 mas grid. See [Postman et al. (2012)](https://doi.org/10.1088/0067-0049/199/2/25) for the survey.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F435W | `hlsp_clash_hst_acs_macs0329_f435w_v1_drz.fits` | 4144.0 |
| F606W | `hlsp_clash_hst_acs_macs0329_f606w_v1_drz.fits` | 4104.0 |
| F814W | `hlsp_clash_hst_acs_macs0329_f814w_v1_drz.fits` | 8168.0 |
| F105W | `hlsp_clash_hst_wfc3ir_macs0329_f105w_v1_drz.fits` | 2814.67 |
| F125W | `hlsp_clash_hst_wfc3ir_macs0329_f125w_v1_drz.fits` | 2514.67 |
| F160W | `hlsp_clash_hst_wfc3ir_macs0329_f160w_v1_drz.fits` | 5029.34 |

The right side of `pair.jpg` shows the [comparison view](https://science.nasa.gov/missions/hubble/hubble-sees-swarm-of-galaxies/). Credit to NASA, ESA and M. Postman (STScI). Image processing by G. Kober (NASA/Catholic University of America). No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products and original SHA-256 manifest in `hubble/src-images/`, along with the [visual comparison](https://assets.science.nasa.gov/dynamicimage/assets/science/missions/hubble/galaxies/clusters/MACS0329-0211_sky_Sreg_flat_FINAL.tif?w=2048&h=2048&fit=clip) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_421_422_427.py 427 --prep --render --export
```

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
