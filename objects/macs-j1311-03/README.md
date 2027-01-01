# DS-457 · MACS J1311−03

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [macs-j1311-03-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.93.0/macs-j1311-03-hubble-layers.zip) (38 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Includes a [1,020 × 868 px native cluster closeup](auxiliary/hubble-6-filters-detail.png).

**2100 × 1840 px** at 0.065″ per pixel. The master is a 16-bit RGB PNG at `hubble/out/hubble-6-filters.png`.

## Rendering and coverage

The CDS colour survey is a contextual reference. Its alignment was checked with 251 F814W peaks. The image follows the WFC3/IR footprint. A narrow central detector gap affects multiple ACS filters. The recipe flags ACS samples under 37% typical weight within 28 pixels of a gap of 50 or more pixels and thin remnants below half weight in that margin. The faint reddish curved feature on the right of the detail appears most strongly in F160W and is also visible in F125W. No physical identification is assumed.

The rectified ACS and WFC3/IR science and weight mosaics share a 65 mas grid. The direction of north is 8.178° left of vertical. The recipe checks a 5 × 5 grid of WCS coordinates against F435W, ignoring legacy detector SIP coefficients on TAN products. All science and weight maps agree within 0.1 pixel. The recipe bilinearly samples calibrated data with finite measurements and positive weights.

The display uses median sky subtraction, asinh stretches and weight-dependent smoothing. Infrared dominates red, visible and infrared contribute to green, and the shorter ACS bands dominate blue. The recipe tests for isolated, sharp outliers above 25 times the noise without support from other filters, or ten times the noise at low weight. Near gaps it excludes low-weight ACS edge samples and detector trails near sharp excesses. The rejection masks mark these samples in white. Residual noise, diffraction and small colour artifacts can remain near bright stars and detector boundaries.

For display, small gaps use normalized neighbouring samples. Larger gaps use the nearest available passband with a local colour adjustment. The unscaled detail (hubble-6-filters-detail.png) covers 1020 × 868 pixels from (540, 432), measured from the master’s top left.

White denotes measured support in each filter mask. The 16-bit grayscale layers have black at unsupported positions. The measured-only control matches the master except at 53,405 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. The stretched layers are intended for display and are unsuitable for photometry.

## Calibrated inputs

All observations were made with the NASA/ESA Hubble Space Telescope and are available through [CLASH](https://archive.stsci.edu/prepds/clash/) at MAST.

| Band | Science file | Exposure seconds |
|---|---|---:|
| F435W | `hlsp_clash_hst_acs_macs1311_f435w_v1_drz.fits` | 4172.0 |
| F606W | `hlsp_clash_hst_acs_macs1311_f606w_v1_drz.fits` | 4158.0 |
| F814W | `hlsp_clash_hst_acs_macs1311_f814w_v1_drz.fits` | 8252.0 |
| F105W | `hlsp_clash_hst_wfc3ir_macs1311_f105w_v1_drz.fits` | 2814.67 |
| F125W | `hlsp_clash_hst_wfc3ir_macs1311_f125w_v1_drz.fits` | 2414.67 |
| F160W | `hlsp_clash_hst_wfc3ir_macs1311_f160w_v1_drz.fits` | 5029.34 |

The right side of `pair.jpg` shows the [comparison view](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/HST/color&width=2400&height=2400&fov=0.0433333333&projection=TAN&coordsys=icrs&ra=197.7575&dec=-3.17772222222&format=jpg). Credit to CDS HiPS HST colour survey, NASA/ESA Hubble. No reference intensities enter the science image. The processing record lists the input filenames, SHA-256 digests, grid geometry and measured support.

## Rebuild

Restore the products, any supplement subfolder and original SHA-256 manifests in `hubble/src-images/`, along with the [visual comparison](https://alasky.cds.unistra.fr/hips-image-services/hips2fits?hips=CDS/P/HST/color&width=2400&height=2400&fov=0.0433333333&projection=TAN&coordsys=icrs&ra=197.7575&dec=-3.17772222222&format=jpg) as `official.jpg`. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week4_457_463_469.py 457 --prep --render --export
```

## Licence of this image

This image uses [CLASH](https://archive.stsci.edu/prepds/clash/) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; CLASH team, PI M. Postman; MAST/STScI, CC BY 4.0. Processing: Mind Margins.
