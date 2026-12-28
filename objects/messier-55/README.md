# Messier 55 · NGC 6809

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [messier-55-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.70.0/messier-55-hubble-layers.zip) (61 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

DS-395 · Hubble ACS/WFC and WFC3/UVIS · 2330 × 2330 px · 16-bit RGB PNG · 0.05 arcsec per pixel

This 116.5 arcsec field covers the cluster centre. ACS exposures from GO-10775 (PI Ata Sarajedini, visit 63, 19 April 2006) supply F606W (284 s) and F814W (324 s). WFC3 exposures from GO-13297 (PI Giampaolo Piotto) supply F275W (1644 s, visit 98, 21 August 2014) and F336W (588 s, visit 99, 28 March 2014). The image uses stellar registration to refine the alignment. Individual stars can move between observing dates.

Blue combines the ultraviolet pair with a smaller contribution from F606W. Green emphasises F606W and red uses F814W. Unsupported ultraviolet areas transition to optical light. Where an ACS exposure lacks support, the master uses local same-band smoothing and where available the two UV measurements. The control flags 19,919 positions lacking one or more bands. Suppressing single-band spikes and limiting UV intensity at low optical signal may attenuate genuine UV-only sources. Bright stars retain diffraction spikes and charge streaks.

The [Hubble UV Globular Cluster Survey](https://archive.stsci.edu/prepds/hugs/) image, Piotto et al. via MAST/STScI, uses a different three-filter UVIS combination. The reference is registered to this four-filter field for comparison.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_346_393_395.py 395 --stage --force --prepare --level --render --export
