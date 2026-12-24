# NGC 1566 — spiral arms in the near infrared

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-1566-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.23.0/ngc-1566-webb-layers.zip) (47 MB). Each grayscale layer shows one stretched filter on the master image grid.

Two warm arms sweep around a bright blue-white nucleus. The 2060 × 3382 field spans 2.16 × 3.55 arcminutes at 0.0629 arcseconds per pixel. North is 5.5° left of vertical.

## Archive inputs

JWST NIRCam programme 2107, observation 025, principal investigator Janice Lee. The four mosaics were observed on 22 November 2022 and total 2,283,111,360 bytes. The target, programme, filters, observing date and exposure times were checked against MAST product headers on 24 December 2026. All four SCI arrays use MJy/sr.

| MAST product | Effective seconds | Signal and display colour |
|---|---:|---|
| jw02107-o025_t007_nircam_clear-f200w_i2d.fits | 2405.040 | broad near-infrared starlight in blue |
| jw02107-o025_t007_nircam_clear-f300m_i2d.fits | 773.048 | 3.0 µm continuum in cyan |
| jw02107-o025_t007_nircam_clear-f335m_i2d.fits | 773.048 | 3.35 µm band including aromatic dust emission in orange |
| jw02107-o025_t007_nircam_clear-f360m_i2d.fits | 858.944 | 3.6 µm light in red |

## Processing and limits

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_ngc1566_laptop.py --layers

The webb/out directory contains webb-4-filters.png in 16-bit RGB, preview.jpg and four stretched 16-bit grayscale images in layers/. The reference JPEG is in webb/src-images/official.jpg.

The script estimates short-period offsets across detector rows on the three long-wave mosaics, using robust medians in overlapping windows. It uses the FITS sky coordinates and weights to project the images to a common long-wave grid. Four subpixel samples integrate the higher-resolution F200W data. The cropped field excludes low-coverage borders. Median peak separations from F335M were 0.233 pixels for F200W, 0.101 for F300M and 0.064 for F360M. None of the four weight maps showed an empty detector gap. There were 19, 22, 26 and 24 weak samples respectively in wavelength order. Small saturated holes use the maximum in their own filter’s immediate rim, and tiny rejected regions use neighbouring samples from that filter. No missing data are filled from other filters.

The grayscale layers show each filter independently. For the colour display, the script reduces the stellar continuum in F335M and F360M by subtracting scaled combinations of F300M and F200W. This separates the emission in the arms from the much brighter stellar bulge. In the bright nucleus and around saturated stars it blends toward directly stretched measurements in all four bands to reduce artefacts from differences between the telescope’s point-spread functions. The colours remain in wavelength order. The final processing adds local contrast and compresses highlights. The display is unsuitable for quantitative measurements.

The [ESA/Webb reference weic2403j](https://esawebb.org/images/weic2403j/) combines NIRCam and MIRI. The selected Week 1 observations use NIRCam alone because the MIRI pointings are offset. The workshop view shows stronger individual knots, less diffuse red emission and a compact bright nucleus. Some residual banding and colour noise remain in faint areas. The saturated centre and bright stellar cores have limited colour information. For 4K footage, start with the full height and follow the arms toward the centre. Motion remains untested.

Science data from JWST NIRCam through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — NASA, ESA, CSA, STScI, J. Lee (STScI), T. Williams (Oxford), R. Chandar (UToledo), D. Calzetti (UMass), PHANGS Team.
