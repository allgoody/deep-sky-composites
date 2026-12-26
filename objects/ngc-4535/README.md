# NGC 4535 · JWST PHANGS

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-4535-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.51.0/ngc-4535-webb-layers.zip) (240 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up, measured-only control, coverage masks, shifts, geometry and rendering settings.

The RGB16 master and eight stretched grayscale layers measure **3,600 × 3,733 px**. The preview measures 1,852 × 1,920 px and the detail measures 1,000 × 970 px. The display grid is 0.0315 arcsec per pixel, close to the short-wave NIRCam sampling. The longer wavelength images have coarser native resolution.

## Archive inputs

Programme 2107, NIRCam observation 033 and MIRI observation 015. Public MAST level 3 mosaics supply the science and weight planes. The SHA-256 ledger identifies the eight calibrated inputs. Display shifts are in output pixels, positive right and down. Missing counts refer to the finished crop.

| Filter | Date | Seconds | Input arcsec/px | Shift x, y | Missing |
|---|---|---:|---:|---|---:|
| F200W | 2023-02-08 | 1202.520 | 0.03075 | +0.00, +0.00 | 41 |
| F300M | 2023-02-08 | 386.524 | 0.06300 | -0.36, -0.24 | 0 |
| F335M | 2023-02-08 | 386.524 | 0.06301 | -0.06, -0.43 | 0 |
| F360M | 2023-02-08 | 429.472 | 0.06301 | -0.09, -0.22 | 0 |
| F770W | 2023-02-08 | 177.600 | 0.11092 | +1.46, +4.32 | 0 |
| F1000W | 2023-02-08 | 244.200 | 0.11092 | +1.31, +4.52 | 0 |
| F1130W | 2023-02-08 | 621.608 | 0.11092 | +1.03, +4.04 | 0 |
| F2100W | 2023-02-08 | 643.808 | 0.11092 | +0.25, +3.44 | 0 |

## Registration and coverage

The FITS world coordinates map each mosaic to the reference orientation. Interpolation of science times weight and the matching weights avoids mixing unsupported samples into the signal. The affine approximation to the tangent-plane transformation differs by at most 0.0000 input pixels at the test grid points. Image registration was checked independently by comparing local peaks and dust structure in overlapping patches. The full projected field is retained. The final median component offsets are below 0.02 px across the NIRCam pairs and below 0.28 px for the dust comparison between F335M and F770W. Local differences between the broad MIRI bands remain larger.

41 positions (0.00031%) lack one or more bands. The RGB display uses same-band neighbourhood interpolation for these holes. The alternate makes them black. White masks indicate measured support. Unsupported values in a grayscale layer are black. Differences in resolution, observing epoch and residual background structure can leave colour fringes and faint detector marks. For quantitative work, use the calibrated observations.

## Rendering

Row offsets on the three long-wave NIRCam mosaics were estimated with overlapping medians, suppressing short-period detector stripes. A broad local brightness estimate compresses the brightest core. The contrast between starlight and dust and the compact 21 micron excess influence the amber colour of bright knots. These are display effects, not quantitative emission measurements. Nonlinear asinh stretches and mild local contrast preserve the bright knots while lifting diffuse dust. The shorter wavelength filters emphasize blue and cyan starlight, while MIRI contributes red and gold dust emission. The workshop adds F200W to the seven distinct bands in the published colour key. Settings, shifts and pre-crop geometry are recorded separately.

Restore the FITS inputs, source metadata and official comparison JPEG under webb/src-images/. Save the source manifest as prefetch-provenance.json or provenance.json in that folder. With the workshop Python, run tools/prepare_phangs_week2.py --id 189 --shifts objects/ngc-4535/webb/out/shifts.json --force --destripe and tools/combine_ngc4535_webb.py --id 189 --settings objects/ngc-4535/webb/out/render-settings.json --export, both with Python isolation enabled.

The [ESA/Webb reference](https://esawebb.org/images/weic2403r/) is used for framing and comparison only. Credit NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), PHANGS Team.
