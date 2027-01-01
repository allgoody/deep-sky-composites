# DS-463 · MACS J1720+35

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j1720-35-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.93.0/macs-j1720-35-hubble-layers.zip) (32 MB). 6 grayscale layers, 11 masks, measured-only control, source checksums and processing notes. Includes a [849 × 784 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

**2080 × 1662 px** at 0.065″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-6-filters.png`.

## Rendering and coverage

The crop follows ESA/Hubble heic1409a with a narrow lateral trim to increase infrared support. The alignment used 214 F814W peaks. Two thin arcs appear below the central galaxy. Five unmeasured positions occur in the foreground star at bottom left. They are (286, 1499), (287, 1499), (288, 1499), (287, 1500) and (288, 1500) in zero-based image coordinates. Only the colour view estimates them using Gaussian-weighted neighbouring pixels at a sigma of two pixels. All layers, band support masks and the control are black there.

The rectified ACS and WFC3/IR science and weight mosaics share a 65 mas grid. The direction of north is 103.301° right of vertical. The recipe checks a 5 × 5 grid of WCS coordinates against F435W, ignoring legacy detector SIP coefficients on TAN products. All science and weight maps agree within 0.1 pixel. The recipe bilinearly samples calibrated data with finite measurements and positive weights.

The display uses median sky subtraction, asinh stretches and weight-dependent smoothing. Infrared dominates red, visible and infrared contribute to green, and the shorter ACS bands dominate blue. The recipe tests for isolated, sharp outliers above 25 times the noise without support from other filters, or ten times the noise at low weight. Near gaps it excludes low-weight ACS edge samples and detector trails near sharp excesses. The rejection masks mark these samples in white. Residual noise, diffraction and small colour artifacts can remain near bright stars and detector boundaries.

For display, small gaps use normalized neighbouring samples. Larger gaps use the nearest available passband with a local colour adjustment. The unscaled detail (hubble-6-filters-detail.png) covers 849 × 784 pixels from (532, 562), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 43,144 positions with incomplete filter support. Those are black in the control. 5 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope and are available through [CLASH](https://archive.stsci.edu/prepds/clash/) at MAST.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F435W | `hlsp_clash_hst_acs_macs1720_f435w_v1_drz.fits` | 4080.0 |
| F606W | `hlsp_clash_hst_acs_macs1720_f606w_v1_drz.fits` | 4040.0 |
| F814W | `hlsp_clash_hst_acs_macs1720_f814w_v1_drz.fits` | 7976.0 |
| F105W | `hlsp_clash_hst_wfc3ir_macs1720_f105w_v1_drz.fits` | 2714.67 |
| F125W | `hlsp_clash_hst_wfc3ir_macs1720_f125w_v1_drz.fits` | 2414.67 |
| F160W | `hlsp_clash_hst_wfc3ir_macs1720_f160w_v1_drz.fits` | 4829.338 |

The right side of `pair.jpg` shows the [comparison view](https://esahubble.org/images/heic1409a/). Credit to NASA, ESA, S. Perlmutter (UC Berkeley, LBNL), A. Koekemoer (STScI), M. Postman (STScI), A. Riess (STScI/JHU), J. Nordin (LBNL, UC Berkeley), D. Rubin (Florida State), and C. McCully (Rutgers University), heic1409a. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://cdn.esahubble.org/archives/images/large/heic1409a.jpg) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_457_463_469.py 463 --prep --render --export
```

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
