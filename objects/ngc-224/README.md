# NGC 224 · a dust lane in Andromeda

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-224-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.26.0/ngc-224-hubble-layers.zip) (69 MB). Each grayscale layer shows one stretched filter on the master image grid. The UV and infrared bands have partial coverage. The panorama locator is a private review file.

Hubble PHAT field B05-F14 · 3680 × 2180 pixels · 145.8 × 86.4 arcsec

The image shows a single resolved patch of M31. The branching band of obscuration crosses the crowded star field to the right of a bright foreground star. See `hubble/out/locator.jpg` for the yellow outline on the much larger panorama.

## Science sources

NASA/ESA Hubble Space Telescope, [PHAT programme 12074](https://www.stsci.edu/cgi-bin/get-proposal-info?id=12074&observatory=HST), PI Julianne Dalcanton. Six calibrated MAST products in `hubble/src-images/`, with names and hashes recorded in `week1-sha256.json`.

| Visit | Date | Camera | Filter | Seconds | Usable area |
|---|---|---|---|---:|---:|
| 14 | 2011-12-14 | WFC3/UVIS | F275W | 1010 | 76.3% |
| 14 | 2011-12-14 | WFC3/UVIS | F336W | 1350 | 76.2% |
| 17 | 2011-08-02 | ACS/WFC | F475W | 1720 | 99.93% |
| 17 | 2011-08-02 | ACS/WFC | F814W | 1520 | 99.91% |
| 14 | 2011-12-14 | WFC3/IR | F110W | 799.23 | 55.4% |
| 14 | 2011-12-14 | WFC3/IR | F160W | 1696.93 | 55.6% |

The queue supplied visit 14 WFC3. The matching ACS parallel pair is in **visit 17**. The MAST footprint polygons, target M31-B05-F14-WFC, image coordinate solutions and common stars confirm the overlap. Visit 14 ACS covers the neighbouring field. The usable fractions above count reprojected pixels above 2.5% of median weight before fine registration and edge taper.

## Geometry and colour

Run `python -I tools/combine_ngc224_laptop.py` from the workshop in the composites environment. The tangent grid is centred at RA 10.9142148°, Dec +41.3863915° with north 71.7° clockwise from up. It follows UVIS sampling at 0.03962 arcsec per pixel. ACS and IR have coarser native sampling. The crop avoids the ACS chip gap.

SCI and WHT are projected together. Median stellar offsets relative to F814W are corrected by less than a pixel. Median radial scatter after translation is 0.14 pixel for 482 ACS matches and 0.12–0.46 pixel for the other bands. ACS F475W and F814W anchor the colour and brightness, with green derived from their combined signal. Separate diffuse and compact stretches preserve the dust lane and bright stars. The two UV filters add blue and the two IR filters add red where each pair is measured. Their contributions taper inside their own footprints and require agreement between the pair to reduce one-band outliers.

The RGB rendering uses local same-filter interpolation at low-weight ACS pixels and along a narrow saturation bleed below the brightest star. Some residual bleed and saturated cores remain. No band supplies another band's missing pixels. The aligned 16-bit greyscale layers keep low-weight samples black and show each individual stretch before cosmetic corrections. These are display products, unsuitable for photometry.

## Review

- `hubble/out/hubble-6-filters.png` is the 16-bit RGB master, with `preview.jpg` and `layers/` beside it.
- [ESA/Hubble heic2501a](https://esahubble.org/images/heic2501a/), 16 January 2025. Credit NASA, ESA, B. Williams (University of Washington).
- `hubble/src-images/official.jpg` is the overall comparison. `official-detail.jpg` is a rotated field crop from the ESA Zoomify JPEG tiles at level 8, x 80–84 and y 17–21. The panorama coordinates give an approximate match at 0.19987 arcsec per pixel. The published optical artwork guides review only. The six-band rendering uses the FITS measurements.
