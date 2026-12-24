# Quasar J0100+2802 and its surrounding field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- `webb-3-filters.png` here is reduced to 7,680 × 3,737 px. The full-size image (12,620 × 6,140 px) is the release file [j0100-2802-webb-3-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.22.0/j0100-2802-webb-3-filters-full.png).
- **Filter layers (webb):** [j0100-2802-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.22.0/j0100-2802-webb-layers.zip) (123 MB). Each grayscale layer shows one stretched filter on the master image grid.

Look just below and to the right of centre, near pixel (6390, 3141) measured from the top left. The compact source with diffraction spikes is the quasar. The three much brighter points toward the right make a useful landmark when zooming into the field.

## Observations

JWST NIRCam programme 1243, PI Simon J. Lilly, observation 001, 22–24 August 2022. All three MAST image mosaics identify the same target, 2MASS J01001301+2802257. The effective exposure values come from the EFFEXPTM headers. Actual coverage varies across each mosaic.

| MAST combined image | Exposure | Display colour |
|---|---:|---|
| jw01243-o001_t001_nircam_clear-f115w_i2d.fits | 17,522.400 s | Blue |
| jw01243-o001_t001_nircam_clear-f200w_i2d.fits | 23,835.624 s | Green |
| jw01243-o001_t001_nircam_clear-f356w_i2d.fits | 6,313.224 s | Red |

The three products total 15,752,427,840 bytes. Checked locally on 24 December 2026. SHA-256 values are in `webb/src-images/week1-sha256.json`.

## Processing

Run from the private workshop with its isolated Python interpreter. Use `--redo` with `--prepare` to refresh cached projections.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_j0100_laptop.py --prepare --layers

The display master is a 12620 × 6140 RGB16 PNG at 0.03125 arcseconds per pixel. The field covers 6.57 × 3.20 arcminutes. North lies 123.38° counterclockwise from up. Outputs under `webb/out/` include the master, a JPEG preview, settings and three stretched 16-bit grayscale layers.

The reference supplies the pointing and roll. Pixel values come exclusively from the three calibrated MAST products. The script projects the science planes by their world coordinates, discards nonfinite samples and zero-weight pixels, and normalises the interpolated result by the valid support. F356W is sampled more coarsely, at about 0.063 arcseconds per pixel in its original mosaic. It is registered to the grid of the two shorter wavelengths. A 90-pixel trim around the grid removes uneven margins. Every retained pixel has support in all three bands. Across 673 compact peaks, median offsets against F115W are (+0.12, +0.36) pixels for F200W and (−0.15, +0.08) for F356W.

The script estimates the changing sky level from smoothed column medians. A narrow, nearly vertical stripe in all three bands crosses the bright stellar group at right. Long cross-sections below the median estimate its profile in each filter separately. Subtraction is restricted to that strip. Each band receives adaptive smoothing in low-signal areas and an independent inverse hyperbolic sine stretch. The colour mixture follows wavelength. A soft roll-off reduces bright-core clipping. The first rendering exposed a green residual in the upper part of the stripe. The second pass extended the initial F356W treatment to both shorter wavelengths, reduced the green weight and adjusted the faint-source stretch.

## Comparison and limitations

The [ESA/Webb EIGER reference](https://esawebb.org/images/EIGER1/) shows this same quasar field. The two versions agree on the arrangement of the diffraction spikes, the close group of galaxies near the lower edge and the quasar location. This rendition has a slightly tighter crop, brighter spikes and a warmer tint to many of the faint galaxies. These are display colours. Use the archive images for photometry. Residual low-level stripes, detector noise and small differences in point spread between bands may remain visible in deep zooms.

A 4K view can pan from the wide field to roughly three times the width-fitted scale before reaching the sampling limit. For a full-height 16:9 view, allow about 2.8×. The quasar is small even at native size. Use a locator outside the image for identification. Still frames were checked. Motion remains untested.

Data from JWST/NIRCam through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — NASA, ESA, CSA, S. Lilly (ETH Zurich), D. Kashino (Nagoya University), J. Matthee (ETH Zurich), C. Eilers (MIT), R. Simcoe (MIT), R. Bordoloi (MIT), R. Mackenzie (ETH Zurich), A. Pagan (STScI).
