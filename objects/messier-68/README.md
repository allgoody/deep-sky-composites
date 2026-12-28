# Messier 68 · NGC 4590

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [messier-68-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.71.0/messier-68-hubble-layers.zip) (68 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

DS-402 · Hubble ACS/WFC and WFC3/UVIS · 2460 × 2460 px · 16-bit RGB PNG · 0.05 arcsec per pixel

The cluster core fills a 123 arcsec field, north up. ACS GO-10775, PI Ata Sarajedini, visit 32 on 7 March 2006 provides F606W (532 s) and F814W (612 s). WFC3 GO-13297, PI Giampaolo Piotto, visit 76 on 21 December 2013 provides F275W (1392 s) and F336W (610 s). Residual stellar fits to F606W use over 2800 matches per UV band with median residuals below 0.06 pixel. Individual stars can move between observing dates.

Blue combines F275W and F336W with some F606W. Green emphasises F606W and red uses F814W. The master transitions to optical light at gaps in the UV observations. It uses local same-filter smoothing at ACS gaps, with guidance from the UV pair when available. The control flags 169 positions lacking one or more bands. Suppressing single-band spikes and limiting UV intensity at low optical signal may attenuate genuine UV-only sources. Bright stars retain diffraction spikes and occasional charge streaks.

The [Hubble UV Globular Cluster Survey](https://archive.stsci.edu/prepds/hugs/) image, Piotto et al. via MAST/STScI, uses a different three-filter UVIS combination. The reference is registered to this four-filter field for comparison.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_362_402.py 402 --stage --force --prepare --level --render --export
