# Messier 22 · NGC 6656

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [messier-22-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.68.0/messier-22-hubble-layers.zip) (65 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

DS-359 · Hubble ACS/WFC and WFC3/UVIS · 2400 × 2400 px · 0.05 arcsec per pixel · 16-bit RGB PNG

The field spans two arcminutes across the cluster. It combines GO 10775 visit 48 (PI Ata Sarajedini, ACS F606W and F814W, 2006), GO 12311 visit 10 (PI Giampaolo Piotto, WFC3 F275W, 2011) and GO 13297 visit 22 (PI Giampaolo Piotto, WFC3 F336W, 2014). We registered each band to F606W using thousands of common stars. The residual stellar offsets in the fits have medians below 0.14 pixel. Some stars may have moved relative to the cluster between visits.

Ultraviolet light supplies most of the blue channel and a small part of green. F606W supplies the rest of green and blue. F814W supplies red. Where WFC3 coverage ends, the UV colour contribution tapers to F606W. Missing ACS positions use normalized Gaussian averaging over nearby measurements in the same band. Where both ultraviolet images support a higher intensity, their weighted combination sets a floor at those positions to retain stars behind saturation trails. A local median test suppresses isolated positive outliers. The brightest stars retain diffraction spikes and saturation trails. An asinh stretch brings out the fainter stars against a dark violet background.

[Hubble UV Globular Cluster Survey](https://archive.stsci.edu/prepds/hugs/) comparison by Piotto et al. via MAST/STScI. The HUGS three-band UVIS colour rendering is matched to the sky area of this four-band reconstruction.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_359_363_415.py 359 --stage --force --prepare --level --render --export
