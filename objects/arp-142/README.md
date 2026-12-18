# Arp 142, the Penguin and the Egg

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** release file [arp-142-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.7.0/arp-142-webb-layers.zip) (192 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

NGC 2936, the Penguin, is the distorted spiral at right. NGC 2937, the Egg, is the smooth elliptical galaxy to its left. A diffuse arch of starlight connects the two. The bright galaxy in the upper right belongs to a different distance.

## Observations

The 4280 × 5977 master uses six NIRCam mosaics from Webb programme 6564, observation 002, target 002. North points 18.5 degrees right of vertical. The field covers 2.23 × 3.11 arcminutes at 0.03125 arcseconds per pixel.

MAST TAP and the FITS headers were checked on 18 December 2026. All six level 3 images are public, dated 6 May 2024, in MJy/sr with 2898.93 s effective exposure per band. The product path is `mast:JWST/product/jw06564-o002_t002_nircam_clear-<filter>_i2d.fits`, with the lower-case filter code below.

| Filter | Principal light | Display RGB | Level |
| --- | --- | --- | ---: |
| f090w | Shortest-wavelength starlight | (0.26, 0.14, 1) | 0.36 |
| f150w | Stellar continuum | (0.12, 0.54, 1) | 0.34 |
| f200w | Stellar continuum | (0.11, 0.96, 0.77) | 0.36 |
| f277w | Stars and dust | (0.90, 0.95, 0.18) | 0.33 |
| f356w | Dust emission and stars | (1, 0.36, 0.15) | 0.252 |
| f444w | Hot dust and stars | (1, 0.085, 0.04) | 0.34 |

## Build

Run from the workshop root.

```powershell
python -I tools/fetch_arp142.py
python -I tools/combine_arp142.py --register --clean --layers --check
```

The downloader checks byte ranges and extracts complete primary, science and weight extensions into local `-sci-wht.fits` files. These 1.61 GB of display inputs retain the original resolution. They omit the error, context and metadata extensions of the 6.29 GB archive products. Use the complete MAST files for scientific work.

The comparison uses [ESA/Webb weic2420f](https://esawebb.org/images/weic2420f/) by NASA, ESA, CSA and STScI. Its astrometry and compact source positions set the framing. All image intensities come from the Webb science arrays. The NIRCam-only release gives a like-for-like comparison and keeps the distant galaxies and dust lanes clear of blur from longer wavelengths.

Both NIRCam modules contribute to this field. We measured the weight maps and sky variation on the final mosaics before choosing a correction. For F090W the robust variation of 32 px sky tiles in a lower-right sample fell from 0.0079 to 0.0059 MJy/sr after sky fitting, column correction and faint-signal smoothing. We used the two-module pilot approach without the separate individual-exposure calibration. A conservative bilinear sky fit excludes the main pair. Overlapping column estimates remove narrow detector bands from the low-signal background. The same-filter rim supplies missing saturated pixels. On the final grid the number of zero-weight pixels per band ranged from 24 to 62 out of 25.6 million, with no uncovered strips. Between 2182 and 4512 compact source matches per filter give median registration residuals of 0.34 to 0.57 master pixels. Extended features receive stronger smoothing in noisy or shallow parts of the mosaic.

## Review

The master is `webb-6-filters.png`. The six full-size 16-bit filter layers in `webb/out/layers/` reconstruct it within one 8-bit step. Only 172 of 25,581,560 pixels differ.

The full view in `comparison.jpg` and native samples in `crops.jpg` show our image on the left and weic2420f on the right. Our Penguin has a clear blue envelope, a visible low-contrast bridge and a pinker nucleus. The Egg also has a pink cast compared with the cream of the press image. ESA resolves more of the finest knots and shows stronger colour variation in the background galaxies. Faint detector banding and mottled noise remain in the dim light between galaxies. Saturated stars have white cores and coloured diffraction spikes.

The three 3840 × 2160 stills in the output folder test the full portrait, a native crop of both galaxies and a 1.5× push. The native crop is the best framing for the pair. The enlarged view makes the grain more obvious, especially at the faint bridge. See `checks.jpg` for detail samples. Motion remains untested.

## Credit

Data: NASA/ESA/CSA James Webb Space Telescope, programme 6564 (PI Macarena Garcia Marin), from MAST/STScI. Processing: Mind Margins.
