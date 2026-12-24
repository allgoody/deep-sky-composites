# Little Gem Nebula (NGC 6818) — revision 2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [little-gem-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.22.0/little-gem-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid.

This revision brings out the cyan inner shell and pink nitrogen ridges against the deeper blue gas. The central star stays compact. Six colour and contrast trials were compared with the first rendering and [ESA/Hubble potw1531a](https://esahubble.org/images/potw1531a/). The outer shell is darker and more violet than in that release. A small part of the lower rim still lies beyond the common detector coverage.

## Reproduction

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_littlegem_v2.py --layers

The separate script writes hubble-3-filters.png, preview.jpg and three grayscale PNGs under layers/ in this directory. The master and layers retain the original 660 × 600 grid at 0.045532 arcseconds per pixel and 16 bits per channel. The file comparison.jpg shows the original, revised and reference images in that order. The reference serves only for visual comparison.

## Archive inputs

The same HST WFPC2 Planetary Camera data from programme 7501, visit 02, principal investigator Arsen R. Hajian, observed 21 April 1998, were checked on 24 December 2026.

| MAST product | Seconds | Signal and display colour |
|---|---:|---|
| hst_7501_02_wfpc2_pc_f502n_u4js02_drz.fits | 460 | [O III] in blue |
| hst_7501_02_wfpc2_pc_f555w_u4js02_drz.fits | 200 | broad V band in green |
| hst_7501_02_wfpc2_pc_f658n_u4js02_drz.fits | 1200 | [N II] in red |

Registration, coverage, sky subtraction and same-filter treatment of detector defects follow the first rendering. The new stretch separates bright broad-band emission from the fainter shell by adjusting each filter’s inverse hyperbolic sine and power curves. Small-scale contrast is concentrated on well-measured gas. Two broader scales separate the shell from the interior. Stellar cores receive less contrast enhancement and lower saturation. A smooth highlight rolloff retains bright ridge structure. No RGB sample reaches the maximum 16-bit value. All emission comes from the three local science images.

Science data from HST WFPC2 through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — ESA/Hubble & NASA. Acknowledgement to Judy Schmidt.
