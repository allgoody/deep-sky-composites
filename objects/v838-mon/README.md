# V838 Monocerotis - the light echo

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [v838-mon-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.15.0/v838-mon-hubble-layers.zip) (12 MB). Each grayscale layer shows one stretched filter on the master image grid.

Light from an earlier outburst illuminates curved sheets of dust around the central star. This view uses Hubble ACS/WFC visits 01, 02 and 03 from 8 February 2004 only. The drizzled pointings overlap across the detector gap. No other echo epoch enters the image.

The 2126 x 2336 pixel image is sampled at 0.0644 arcsec per pixel. North points 48.7 degrees left of vertical. The frame excludes 56 pixels on each side of the comparison grid, leaving complete coverage in each band.

| Band | Signal | Display colour | Total exposure |
| --- | --- | --- | --- |
| F435W | Blue reflected light | Blue | 5250 s |
| F606W | Broad visible light | Green | 1050 s |
| F814W | Far-red and near-infrared light | Red | 300 s |

Run `python -I tools/combine_v838_mon.py --layers` from the workshop root. Each band is placed on a common tangent grid and sky levels are measured at the top of the frame. The combination rejects inconsistent measurements across visits. A second check suppresses isolated single-band particle hits. Signal-dependent smoothing, separate asinh stretches, restrained colour saturation and local contrast preserve the bright inner arcs.

Compared against [ESA/Hubble heic0405a](https://esahubble.org/images/heic0405a/). The red central region, the brighter northern arc and the detached southern wisps match the release. The background is darker. Some fine colour speckling remains where fewer exposures overlap. The bright stars are saturated in the source material. Start near the core (1150, 1150) and follow the rim to (825, 620) or (1640, 1040). Keep a held 4K view below 1.4 screen pixels per image pixel and a brief push below 1.7.

Data: NASA/ESA Hubble Space Telescope, programme 10089 (PI Keith Noll), from MAST/STScI. Processing: Mind Margins.

## Display layers and observations

Each grayscale 16-bit PNG uses the master grid. To recover the stretched channel before mixing, divide by 65535 and multiply by 5. The final image uses a soft highlight rolloff. These display layers are unsuitable for photometry. Coordinates above are measured from the upper left.

Archive headers checked 20 December 2026.

| Date (UTC) | Product | Exposure |
| --- | --- | ---: |
| 2004-02-08 | `hst_10089_01_acs_wfc_f435w_j8wt01_drc.fits` | 1750.00 s |
| 2004-02-08 | `hst_10089_01_acs_wfc_f606w_j8wt01_drc.fits` | 350.00 s |
| 2004-02-08 | `hst_10089_01_acs_wfc_f814w_j8wt01_drc.fits` | 100.00 s |
| 2004-02-08 | `hst_10089_02_acs_wfc_f435w_j8wt02_drc.fits` | 1750.00 s |
| 2004-02-08 | `hst_10089_02_acs_wfc_f606w_j8wt02_drc.fits` | 350.00 s |
| 2004-02-08 | `hst_10089_02_acs_wfc_f814w_j8wt02_drc.fits` | 100.00 s |
| 2004-02-08 | `hst_10089_03_acs_wfc_f435w_j8wt03_drc.fits` | 1750.00 s |
| 2004-02-08 | `hst_10089_03_acs_wfc_f606w_j8wt03_drc.fits` | 350.00 s |
| 2004-02-08 | `hst_10089_03_acs_wfc_f814w_j8wt03_drc.fits` | 100.00 s |
