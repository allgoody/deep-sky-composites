# NGC 2835 · JWST PHANGS

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-2835-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-2835-webb-layers.zip) (282 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up, measured-only control, coverage masks, shifts, geometry and rendering settings.

The RGB16 master and eight stretched grayscale layers measure **3,826 × 4,033 px**. The preview measures 1,821 × 1,920 px and the detail measures 1,200 × 850 px. The additional 805 × 580 px detail shows the two small galaxies at lower left. The display grid is 0.0315 arcsec per pixel, close to the short-wave NIRCam sampling. The longer wavelength images have coarser native resolution.

## Archive inputs

Programme 2107, NIRCam observation 027 and MIRI observation 009. Public MAST level 3 mosaics supply the science and weight planes. The SHA-256 ledger identifies the eight calibrated inputs. Display shifts are in output pixels, positive right and down. Missing counts refer to the finished crop.

| Filter | Date | Seconds | Input arcsec/px | Shift x, y | Missing |
|---|---|---:|---:|---|---:|
| F200W | 2023-05-07 | 1202.520 | 0.03074 | +0.00, +0.00 | 37 |
| F300M | 2023-05-07 | 386.524 | 0.06300 | +0.00, +0.00 | 0 |
| F335M | 2023-05-07 | 386.524 | 0.06300 | +0.00, +0.00 | 0 |
| F360M | 2023-05-07 | 429.472 | 0.06300 | +0.00, +0.00 | 0 |
| F770W | 2023-05-07 | 177.600 | 0.11091 | -0.30, -2.35 | 0 |
| F1000W | 2023-05-07 | 244.200 | 0.11091 | -0.60, -2.04 | 0 |
| F1130W | 2023-05-07 | 621.608 | 0.11091 | -0.65, -2.17 | 0 |
| F2100W | 2023-05-07 | 643.808 | 0.11091 | +0.64, -0.79 | 0 |

## Registration and coverage

The FITS world coordinates map each mosaic to the reference orientation. Interpolation of science times weight and the matching weights avoids mixing unsupported samples into the signal. The affine approximation to the tangent-plane transformation differs by at most 0.0000 input pixels at the test grid points. Image registration was checked independently by comparing local peaks and dust structure in overlapping patches. The crop trims 18, 42, 42, 20 pixels from left, top, right and bottom respectively.

37 positions (0.00024%) lack one or more bands. The RGB display uses same-band neighbourhood interpolation for these holes. The alternate makes them black. White masks indicate measured support. Unsupported values in a grayscale layer are black. Differences in resolution, observing epoch and residual background structure can leave colour fringes and faint detector marks. For quantitative work, use the calibrated observations.

## Rendering

Nonlinear asinh stretches and mild local contrast preserve the bright knots while lifting diffuse dust. The shorter wavelength filters emphasize blue and cyan starlight, while MIRI contributes red and gold dust emission. The workshop adds F200W to the seven distinct bands in the published colour key. Settings, shifts and pre-crop geometry are recorded separately.

Restore the FITS inputs, source metadata and official comparison JPEG under webb/src-images/. Save the source manifest as prefetch-provenance.json or provenance.json in that folder. With the workshop Python, run tools/prepare_phangs_week2.py --id 171 --shifts objects/ngc-2835/webb/out/shifts.json --force and tools/render_phangs_week2.py --id 171 --settings objects/ngc-2835/webb/out/render-settings.json --export, both with Python isolation enabled.

The [ESA/Webb reference](https://esawebb.org/images/weic2403l/) is used for framing and comparison only. Credit NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team.
