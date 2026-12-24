# Sagittarius C

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [sagittarius-c-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.21.0/sagittarius-c-webb-layers.zip) (74 MB). Each grayscale layer shows one stretched filter on the master image grid.

The dark cloud at left frames a compact coral source. Cyan emission and thin filaments fan across the lower centre. A second warm complex sits near the right edge. The 5554 × 2158 frame covers 5.82 × 2.26 arcminutes at 0.062897 arcseconds per pixel. North is about 91.4° clockwise from up.

## Archive inputs

The four JWST NIRCam mosaics from MAST total 2,813,460,480 bytes. Headers checked on 24 December 2026 identify programme 4147, observation 012, investigator Samuel Thomas Crowe and target SGR-C. All exposures date to 22 September 2023. The SCI planes use MJy/sr.

| MAST product | Effective seconds | Display colour |
|---|---:|---|
| jw04147-o012_t001_nircam_f150w2-f162m_i2d.fits | 1739.358 | blue |
| jw04147-o012_t001_nircam_clear-f360m_i2d.fits | 773.046 | blue-grey |
| jw04147-o012_t001_nircam_f405n-f444w_i2d.fits | 1739.358 | cyan |
| jw04147-o012_t001_nircam_f444w-f470n_i2d.fits | 1739.358 | red-orange |

## Processing and limits

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_sagittariusc_laptop.py --layers

The webb/out directory holds webb-4-filters.png in 16-bit RGB, preview.jpg and four stretched 16-bit grayscale PNGs in layers/. The registered floating-point arrays are local working files. The reference JPEG is in webb/src-images/official.jpg.

The FITS world coordinates map each filter onto the native F360M grid. The script weights samples by WHT and integrates four subpixel samples for F162M. Median stellar offsets from F360M were 0.091 pixels for F162M, 0.039 for F405N and 0.038 for F470N, each with over 10,000 matches. The crop excludes low-coverage outer edges. Small bright holes consistent with saturated stars receive the local rim maximum in that filter. Other holes up to ten pixels receive a weighted Gaussian interpolation from that filter. F360M retains 79 unmeasured pixels at zero. No band supplies missing data to another.

Eleven display trials balanced the dense star field with the gas. Each filter receives a fixed background subtraction and smoothing of weak signals. A morphological opening separates extended emission from small stellar peaks so the emission can be strengthened before the inverse hyperbolic sine stretch. The final curves lower the sky thresholds to show more faint stars and blue gas. A mild luminance lift with exponent 0.88, local contrast adjustment, colour saturation and highlight compression follow the RGB mix. Use the original FITS for measurements.

The [ESA/Webb reference](https://esawebb.org/images/weic2328a/) shows similar framing with stronger cyan filaments and a brighter sky. The [NASA colour key](https://science.nasa.gov/asset/webb/sagittarius-c-nircam-compass-image/) assigns orange to F360M. Here F360M uses a cooler colour to keep the workshop sequence ordered by wavelength. Expect a darker cloud, differences in stellar colour and some noise and halos near bright stars. Review motion around the central cloud and cyan filaments before pushing in. A width of 3840 pixels allows about 1.45× from a width-fit start. Motion remains untested.

Science data from JWST NIRCam through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — NASA, ESA, CSA, STScI, S. Crowe (UVA).
