# G347.3−0.5 · Northwest rim

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

`chandra-3-bands.png` • 2000 × 2000 px • RGB16 • 0.492″ per pixel.

This is the bright northwest rim of RX J1713.7−3946. The 2011 ACIS-I pointing preserves the narrow shock crests. The earlier ObsID 736 is excluded to avoid blurring expansion over a decade. The detector-oriented display uses a −34.5063° rotation parameter. The blue-violet and white master encodes combined X-ray intensity using exposure-normalized fine and broad smoothing with local contrast.

The comparison shows a matched 1360 × 1360 px interior window from x=410, y=550. Registration uses a similarity fit between different epochs and is approximate.

An earlier second view added radio data. It was withdrawn on 2027-01-01 because it contained MeerKAT data, which are not free for commercial use. This image contains Chandra data only.

## Credit

> NASA/CXC. Processing: Mind Margins.

Our processing is [CC0](../../LICENSE.md).

## Measurements

NASA/CXC Chandra ACIS ObsID 12671 (2011-07-01, 89.87 ks). The event WCS and chip good-time intervals set the positions and time selection. Energy intervals in eV are 550–1200, 1200–1950, 1950–7000 with exclusive upper limits. Counts within the displayed field are 78,582, 244,646, 290,856. The exposure image estimates geometric coverage from detector occupancy, dither and chip live time. It omits effective-area, PSF and vignetting corrections. Every position has geometric exposure. Treat colours and brightness as display choices.

## Comparison and reproduction

[Published comparison](https://chandra.harvard.edu/photo/2007/2snr/g347_chandra.jpg) by NASA/CXC/SAO/P. Slane et al.. The reference contributes no science pixels. Restore the original input folders and SHA-256 ledgers under `objects/g347-3-0-5/chandra/src-images`. Keep `tools/week4_acis_geometry.py` alongside the recipe and run from the workshop root.

    python.exe -I tools/combine_week4_557_558_563.py 557 --prepare --force --project --compute --export
