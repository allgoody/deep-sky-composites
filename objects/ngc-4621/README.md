# NGC 4621 (Messier 59)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4621-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.73.0/ngc-4621-hubble-layers.zip) (41 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

Hubble ACS/WFC with WFC3 guidance · 2,136 × 2,160 px · 16-bit RGB · 0.05 arcsec per output pixel

This off-centre view places the galaxy's luminous core at upper left. Two much smaller galaxies lie near the right edge, beyond the brightest part of the halo.

## Data and processing

NASA/ESA Hubble observations from MAST at STScI. Programme 9401 (P. Côté) observed this field on 19 July 2003. The 750 s ACS F475W and 1,210 s ACS F850LP frames supply blue and red. Green blends the two channels. The display uses an inverse hyperbolic sine stretch, fine-scale contrast enhancement and a rose-to-violet colour balance. [Comparison image from NASA's Hubble Messier catalogue](https://science.nasa.gov/mission/hubble/science/explore-the-night-sky/hubble-messier-catalog/messier-59/), ESA/Hubble & NASA, P. Côté.

The gap between ACS detectors crosses the halo in both bands. In the display, WFC3/IR F110W from programme 18027 (J. Jensen, 28 February 2026) supplies most of the missing structure. WFC3/UVIS F475W from programme 14067 (C. Ahn, 9 May 2016, pointing M59-UCD3) covers the outer end. We checked FITS registration against matched compact sources. For each ACS band, we scaled the guides using local intensity ratios measured on each side of the gap and tapered the contribution across 13 output pixels. Two isolated unsupported positions in F850LP used weighted immediate neighbours.

The control leaves all 116,548 positions missing either ACS band black. The guide masks mark 174,953 positions using F110W and 21,207 using UVIS F475W including transition zones, with overlap. The guided colour in these areas is approximate. Fine streaks and noise remain. The comparison spans multiple observing epochs and the guides have different spatial resolution and spectral response. Restore the two supplemental FITS and provenance.json to hubble/src-images/supplement.


## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_379_396_419.py 419 --stage --force --prepare --level --render --export
