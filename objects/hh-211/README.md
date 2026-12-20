# HH 211 — Herbig–Haro 211

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [hh-211-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.15.0/hh-211-webb-layers.zip) (46 MB). Each grayscale layer shows one stretched filter on the master image grid. The included layers.json gives the mixing recipe.

Two opposing infrared outflows lead back to a dark central region. A narrow chain of knots runs inside the broader cavities. Detached bow shocks extend beyond both bright lobes.

**Webb NIRCam** · `webb-8-filters.png` · 3846 × 3085 pixels, approximately 0.0314 arcsec per pixel. North points about 14.5 degrees left of vertical. The long-wavelength data have a coarser native sampling of approximately 0.063 arcsec per pixel.

## Observations

JWST programme 1257, PI Thomas P. Ray, observation 003, target 005, 28 August 2022 UTC. All eight products are public level 3 mosaics from MAST. Times below are the effective exposures in their FITS headers.

| Filter | Principal contribution | Display colour | Seconds | Archive product |
|---|---|---|---:|---|
| F162M | Short-wavelength starlight and scattered light | Violet | 300.628 | `jw01257-o003_t005_nircam_f150w2-f162m_i2d.fits` |
| F164N | Ionised iron and nearby continuum | Violet | 1288.416 | `jw01257-o003_t005_nircam_f150w2-f164n_i2d.fits` |
| F210M | Near-infrared continuum and molecular features | Blue | 300.628 | `jw01257-o003_t005_nircam_clear-f210m_i2d.fits` |
| F323N | Molecular hydrogen | Blue | 644.208 | `jw01257-o003_t005_nircam_f322w2-f323n_i2d.fits` |
| F335M | 3.3 µm aromatic band and continuum | Cyan | 300.628 | `jw01257-o003_t005_nircam_clear-f335m_i2d.fits` |
| F460M | CO band and continuum | Yellow-green | 300.628 | `jw01257-o003_t005_nircam_clear-f460m_i2d.fits` |
| F466N | CO band | Orange | 644.208 | `jw01257-o003_t005_nircam_f444w-f466n_i2d.fits` |
| F470N | Molecular hydrogen | Red | 644.208 | `jw01257-o003_t005_nircam_f444w-f470n_i2d.fits` |

## Method

Run `python -I tools/combine_hh_211.py --layers` from the workshop root. The script subtracts detector row patterns on the native grids, projects the science planes with exposure weights and refines the framing with matched stellar positions. It corrects residual column patterns, interpolates small detector defects within each band and suppresses isolated particle hits and offset red/green detector pairs along the top edge. The upper 56 rows are excluded because three short-wave filters have a gap there. The common frame uses one NIRCam module.

Low-signal backgrounds are smoothed more strongly than resolved jet structure. Each measured band receives a separate inverse hyperbolic sine stretch before colour mixing, local contrast and highlight compression. The eight 16-bit grayscale layers show the stretched filter contributions. The JSON file supplies their RGB weights and levels. The colours encode wavelength and the processed layers are unsuitable for photometry.

## Comparison and limitations

Compared with [ESA/Webb weic2322a](https://esawebb.org/images/weic2322a/) (ESA/Webb, NASA, CSA, T. Ray, Dublin Institute for Advanced Studies). The reference guided the framing, stellar registration and global display levels. All image pixels derive from the eight science mosaics.

The pink bows, inner knots and blue cavity walls correspond to the published structures. Our field is darker and the bright knots are warmer. Residual low-level banding and a few small coloured specks remain, particularly near the top edge. Bright stars show diffraction spikes and mottled saturated cores. Avoid close inspection of the top-left star glare. The faintest diffuse structure is uncertain.

For a 4K frame, follow the lower-left bow (920, 2230) through the obscured source near (1910, 1490) to the inner knot chain near (2270, 1230) and the upper-right bow (2870, 670). Coordinates start at the upper left. Keep a held view around 1:1 and a brief push below 1.4 display pixels per output pixel.

Data: NASA/ESA/CSA James Webb Space Telescope, programme 1257 (PI Thomas P. Ray), from MAST/STScI. Processing: Mind Margins.
