# Arp-Madore 2026-424 · ESO 285-19

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [am-2026-424-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.27.0/am-2026-424-hubble-layers.zip) (8 MB). Each grayscale layer shows one stretched filter on the master image grid.

## Revision 2

A midtone lift based on smoothed brightness opens both inner halos. Stronger colour separation in the outer ring brings out its cyan-blue knots. Additional smoothing at low signal limits noise. The framing and input files are unchanged.

Hubble ACS/WFC · 1632 × 1766 pixels · 0.05 arcsec per pixel · 1.36 × 1.47 arcmin

Two luminous galaxy nuclei sit inside a broken blue ring. The dust around the nucleus on the right winds across its bright stellar background. The image follows the [ESA/Hubble release heic1919a](https://esahubble.org/images/heic1919a/) of 28 October 2019. Reference credit NASA, ESA, J. Dalcanton, B.F. Williams, and M. Durbin (University of Washington). The published JPEG was used to compare framing and rendering.

## Observations

The two NASA/ESA HST archive images come from different observing dates. The MAST SCI and WHT planes provide all image measurements and coverage. See `hubble/src-images/week1-sha256.json` for hashes.

| Product | Date | PI | Exposure | Mapping |
|---|---|---|---|---|
| hst_15446_7l_acs_wfc_f606w_jdrz7l_drc.fits | 19 June 2019 | Dalcanton | 780 s | Blue |
| hst_15756_01_acs_wfc_f814w_jdzu01_drc.fits | 8 July 2019 | Grogin | 780 s | Red |

## Rendering

Run `python -I tools/combine_am2026424_laptop_v2.py --layers` from the workshop in the composites environment. North lies 0.7° clockwise from up. Weight-based reprojection onto the native ACS grid is followed by a 0.15 pixel correction in F606W. The median scatter for 87 common sources is 0.17 pixel.

The two bands have separate sky offsets and a common display stretch after scaling. Outlier screening uses the other filter to check for supporting structure and is more sensitive where coverage is thin. Repairs to detector hits and very low-weight pixels use nearby samples within the affected band. Green is a synthetic blend. Signal-dependent smoothing, inverse hyperbolic sine compression, multiscale local contrast and a soft highlight rolloff preserve the faint ring and bright nuclei. Some background grain remains, especially where fewer exposures overlap toward the lower left.

The master `hubble/out/v2/hubble-2-filters.png` is 16-bit RGB. Its companion `preview.jpg` and stretched greyscale 16-bit `layers/F606W.png` and `layers/F814W.png` are display products. Use the FITS files for photometry.
