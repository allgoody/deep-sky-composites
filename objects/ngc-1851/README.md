# NGC 1851

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-1851-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.72.0/ngc-1851-hubble-layers.zip) (78 MB). 6 grayscale layers, 14 masks, measured-only control, source checksums and processing notes.

DS-408 · Hubble ACS/WFC and WFC3/UVIS · 2300 × 2300 px · 16-bit RGB PNG · 0.05 arcsec per pixel

This north-up 115 arcsec field covers the central cluster. F275W and F336W contribute most of the blue channel, F606W dominates green and F814W supplies red. The display compresses bright stars and preserves much of the resolved core. A three-filter [HUGS comparison](https://archive.stsci.edu/prepds/hugs/) by Piotto et al. via MAST/STScI is registered to the same crop using 900 stellar matches.

| Filter | Instrument | Programme and visit | Date | Seconds |
|---|---|---|---|---:|
| F275W | WFC3/UVIS | GO-12311, visit 12 | 2 January 2011 | 2576 |
| F336W | WFC3/UVIS | GO-13297, visit 21 | 3 July 2014 | 1812 |
| F606W | ACS/WFC | GO-10775, visit 10 | 1 May 2006 | 1770 |
| F814W | ACS/WFC | GO-10775, visit 10 | 1 May 2006 | 1770 |

The ultraviolet programmes were led by Giampaolo Piotto and the optical programme by Ata Sarajedini. Stellar registration refined the WCS solution. Proper motions and stellar variability can affect colour between epochs.

## Recovery of bright stars

Severe charge bleeding in the combined ACS images extends diagonally across the cluster. Two 20 s component exposures from the same programme and visit, j9l910au in F606W and j9l910b6 in F814W, recover most of this light. These exposures already contribute to the combined products. Their separate reductions introduce no extra observing time. Fits to 2696 and 2622 stars give respective median offsets of 0.041 and 0.056 pixel after alignment.

White in each saturation mask indicates the full area considered for replacement, including the feathered edges. The master blends in the shorter same-band samples at high count rates or where the long exposure greatly exceeds the short one. The two short-exposure diagnostic layers show the registered measurements. Their unsupported masks include the ACS detector gap. The original charge trails remain visible in the measured-only control.

The brightest giants can saturate even the short exposures. At affected positions, detector gaps and isolated short-frame outliers, the display uses a scaled F336W intensity guide. Small gaps in the combined ACS images use same-band Gaussian interpolation with a floor from the measured UV pair. The UV-guide masks mark 76,696 F606W positions and 72,876 F814W positions including the UV floor where it influenced the result. Across both masks, **84,978 distinct positions out of 5,290,000 (1.61%)** use this guidance before final display smoothing. Colour there is approximate. Isolated spike rejection can attenuate genuine UV-only sources. Some saturation and short residual streaks remain.

The measured-only control blacks out 4168 positions missing at least one of the four primary filters. The master transitions toward optical light at UV coverage gaps. None of the exposure blends or colour assignments are suitable for photometry.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the four drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. Under hubble/src-images/supplement restore the two individual 20 s DRC products and their provenance.json. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_375_382_408.py 408 --stage --force --prepare --short --level --render --export
