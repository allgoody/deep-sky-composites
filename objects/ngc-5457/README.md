# NGC 5457 (M101) · HGGK 681 field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-5457-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.75.0/ngc-5457-webb-layers.zip) (147 MB). 8 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

Webb NIRCam · 3,500 × 3,000 px · 16-bit RGB · 0.031226782 arcsec per output pixel

This 109.29 × 93.68 arcsecond view samples a star-forming field on M101's northern outskirts. A scattering of hot stars and pink emission knots appears against more distant galaxies. M101's nucleus is outside the frame.

## Observations and processing

NASA/ESA/CSA James Webb Space Telescope NIRCam images from MAST at STScI, programme 3429 (Christopher Clark), observation 014, 12 April 2024. The field is centred at RA 210.81354082°, Dec +54.58838765°. North is 11.17525° clockwise from up. The output follows the short-wave sampling. The longer-wavelength observations have coarser native resolution.

The short wavelengths F090W, F150W and F200W anchor the blue stars. F300M, F335M, F360M and F444W give warmer colours to redder sources. The display also highlights emission relative to the surrounding continuum in F187N (near Paschen-alpha) and F335M (near the 3.3 micron feature). These colour differences are illustrative.

We projected each calibrated science image onto a common tangent plane. All eight filters cover the entire rectangle. In each quadrant, 226–491 compact peaks in each other band match F090W within four pixels. Median integer offsets are zero for each quadrant and band. Each white support mask marks measured samples. The measured-only control equals the master throughout.

The source mosaics show strong changes in the background between detector regions. For display, the processing removes a clipped local sky estimate, adjusts row and column offsets from overlapping medians, and dampens low-level fluctuations in noisier areas. It preserves part of the large-scale background in F335M and F444W. Faint residual striping and uneven depth can survive, particularly near the centre. This treatment attenuates some diffuse emission. Use the archive data for photometry.

## Optical comparison

The comparison uses the [Pan-STARRS1 image service at STScI](https://ps1images.stsci.edu/) with i, r and g mapped to red, green and blue. Skycell 2381.063 was sampled at the coordinates above in a 540 × 540 pixel cutout. The comparison is smoothed and aligned using 61 compact sources to show the same field at optical wavelengths. It contributes no pixels to the Webb composite.

## Files and reproduction

The workshop's webb/out folder includes the eight stretched layers, eight coverage masks, processing.json with identifiers, checksums and coverage counts, and image-dimensions.csv with measured dimensions. Restore the NIRCam i2d files and Pan-STARRS1 official.jpg under webb/src-images. The comparison request is recorded in upper-reference.json. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_349.py 349 --export
