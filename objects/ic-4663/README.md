# IC 4663

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-4663-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.21.0/ic-4663-hubble-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid.

The central shell spans most of the 530 × 530 pixel field. The asymmetric red filament below the lower rim is prominent in F658N. The star near the centre and the bright field star at the right edge are present in all three images.

## Observations

Hubble WFPC2 Planetary Camera, programme 7501, visit 65, 4 August 1998. Verified against the headers and [MAST product list](../../research/old-data-check/products/ic4663.csv) on 24 December 2026. Principal investigator Arsen R. Hajian. These three products total 705,934,080 bytes.

| MAST product | Seconds | Display colour |
|---|---:|---|
| hst_7501_65_wfpc2_pc_f502n_u4js65_drz.fits | 520 | [O III] in blue |
| hst_7501_65_wfpc2_pc_f555w_u4js65_drz.fits | 320 | Broad V band in green |
| hst_7501_65_wfpc2_pc_f658n_u4js65_drz.fits | 1020 | [N II] in red |

North is 116.3° clockwise from up. The plate scale is 0.045532 arcseconds per pixel, giving a 24.13-arcsecond field. The detector context map restricts the field to the Planetary Camera. F555W records nebular light as well as starlight.

## Reproduction

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_ic4663_laptop.py --layers

The 16-bit RGB PNG is hubble/out/hubble-3-filters.png. The JPEG preview and three 16-bit grayscale layers are in hubble/out/preview.jpg and hubble/out/layers/.

The WCS required about nine pixels of relative horizontal correction for F555W and F658N, measured using four stars. One weight-aware warp per band applies the rotation and translation together. Low-weight pixels below 7% of the median are interpolated within each band. Noise estimation uses outer sky. Narrow spikes are rejected away from compact stellar peaks. The faint [N II] signal varies in broad patches, so that layer has stronger smoothing away from the bright knots. An inverse hyperbolic sine stretch, shared faint-sky transition, mild local contrast and a soft shoulder retain the detail across the lobe. The brightest stars use V-band luminance and reduced chroma. The image is for display, not photometry.

Seven colour trials addressed the red noise, false stellar masks on nebular knots and green rims on stars. A few faint green and red specks remain. The red filament is slightly soft at high magnification. In 4K footage keep the inset near 1,400 pixels wide and limit a short push-in to about 2,100 pixels. Motion remains untested.

## Comparison and credits

The [STScI/MAST Galactic Planetary Nebula Gallery](https://archive.stsci.edu/hst/mcpn/galactic/gpn_caption.html) includes a [576 × 576 image of IC 4663](https://archive.stsci.edu/hst/mcpn/galactic/images/ic4663.jpg) using the same three filters. Our crop is slightly tighter. The arc on the left and the red extension below the rim agree in position. The workshop rendering has a darker sky and less magenta in the star cores. Smoothing reduces high-frequency texture in the dim regions.

Science data from HST/WFPC2 through MAST/STScI. Workshop processing by Mind Margins.

Reference credit: STScI/MAST, Hajian, Balick, Terzian, Panagia, Bond.
