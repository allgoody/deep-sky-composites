# NGC 6822 (Barnard's Galaxy)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [ngc-6822-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.16.0/ngc-6822-webb-layers.zip) (137 MB). Each grayscale layer shows one stretched filter on the master image grid.

A 5376 × 3584 field covering a central emission complex and a compact cluster. The [ESA/Webb reference](https://esawebb.org/images/potm2309a/) shows a wider field. Our comparison uses the corresponding crop. The cluster lies near the lower left and red emission knots run across the right half. For a 4K frame, the full width allows a 1.4× push at native resolution.

## Observations

NASA/ESA/CSA James Webb Space Telescope, NIRCam programme 1234 (PI Margaret Meixner). The four calibrated mosaics from MAST/STScI begin on 5 September 2022. Each filename follows the pattern `jw01234-c1002_t000_nircam_clear-<filter>_i2d.fits` with the filter in lowercase.

| Filter | Display contribution |
| --- | --- |
| F115W | Blue and some green |
| F200W | Green and some blue |
| F356W | Red and a little green |
| F444W | Red |

## Processing

Run `python -I tools/combine_ngc_6822.py` from the workshop root with NumPy, OpenCV, FFmpeg and Astropy. Place the mosaics in `objects/ngc-6822/webb/src-images/`. WCS registration places the science arrays on the F115W grid. Isolated missing samples use nearby finite values in their own filter. The short-wave channels receive a partial background correction before logarithmic stretching and colour mixing. Broad diffuse emission and the sky level can differ from the official reduction. The image is for display, not photometry.

The full-resolution display PNG uses 8 bits per channel. The workshop retains the 16-bit RGB version in `before/webb-4-filters-16bit.png` and the four 16-bit monochrome layers in `out/layers/`. No AI processing, enlargement or observatory publicity image pixels were used.

Processing by Mind Margins.
