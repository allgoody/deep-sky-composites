# G347.3−0.5 · Northwest rim

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g347-3-0-5-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.105.0/g347-3-0-5-chandra-layers.zip) (33 MB). 4 grayscale layers, 2 masks, measured-only control, source checksums and processing notes. Includes a [2,000 × 2,000 px Chandra and MeerKAT radio](auxiliary/chandra-multi.png).

`chandra-3-bands.png` • 2000 × 2000 px • RGB16 • 0.492″ per pixel. All full-frame images share this grid.

This is the bright northwest rim of RX J1713.7−3946. The 2011 ACIS-I pointing preserves the narrow shock crests. The earlier ObsID 736 is excluded to avoid blurring expansion over a decade. The detector-oriented display uses a −34.5063° rotation parameter. The blue-violet and white master encodes combined X-ray intensity using exposure-normalized fine and broad smoothing with local contrast. The three energy maps are also available separately.

The second view, `chandra-multi.png`, adds the MeerKAT Galactic Plane Survey broadband continuum in rose. SMGPS at 1.36 GHz has an 8″ beam and 1.5″ sampling. Its Galactic WCS was mapped to the ACIS grid and all output pixels have radio support. Credit SARAO/MeerKAT and the [SMGPS team](https://doi.org/10.48479/3wfd-e270). The comparison shows a matched 1360 × 1360 px interior window from x=410, y=550. Registration uses a similarity fit between different epochs and is approximate.

## Measurements and controls

NASA/CXC Chandra ACIS ObsID 12671 (2011-07-01, 89.87 ks). The event WCS and chip good-time intervals set the positions and time selection. Energy intervals in eV are 550–1200, 1200–1950, 1950–7000 with exclusive upper limits. Counts within the displayed field are 78,582, 244,646, 290,856. The exposure image estimates geometric coverage from detector occupancy, dither and chip live time. It omits effective-area, PSF and vignetting corrections. The white ACIS mask marks 0 positions with zero geometric exposure. The measured-only control shows unsmoothed counts scaled logarithmically per channel. Separate intensity layers use independent display stretches. Treat colours and brightness as display choices.

## Comparison and reproduction

[Published comparison](https://chandra.harvard.edu/photo/2007/2snr/g347_chandra.jpg) by NASA/CXC/SAO/P. Slane et al.. The reference contributes no science pixels. See `processing.json` for hashes, display parameters and coverage. Restore the original input folders and SHA-256 ledgers under `objects/g347-3-0-5/chandra/src-images`. Keep `tools/week4_acis_geometry.py` alongside the recipe and run from the workshop root.

    python.exe -I tools/combine_week4_557_558_563.py 557 --prepare --force --project --compute --export

See `image-dimensions.csv` for the individual image sizes.
