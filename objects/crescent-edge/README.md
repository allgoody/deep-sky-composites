# Crescent Nebula (NGC 6888), edge

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `crescent-edge-hubble-layers.zip` (24 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The blue oxygen front borders a warm network of hydrogen and nitrogen filaments. This 3600 × 1880 image samples one part of the shell. Its field spans approximately 2.38 × 1.24 arcminutes at 0.03962 arcseconds per pixel. North is 69.56 degrees clockwise from up. The bright star at right is a field star in this crop.

## Data

Hubble WFC3/UVIS programme 17882, PI Christopher Britt. Checked the local MAST download manifest, the calibrated product headers and the [STScI programme description](https://www.stsci.edu/hst-program-info/download/hst/pdf/17882/) on 18 December 2026. All five images used here are from visit 02, 5 July 2025. The proposal describes guide-star problems in the March visit. Our review of its images showed degraded detail. We used the July repeat only, with the blue filter specified in the delivered FITS files.

| MAST product | Seconds | Pivot nm | Signal | RGB and level |
| --- | ---: | ---: | --- | --- |
| hst_17882_02_wfc3_uvis_f438w_ifiv02_drc.fits | 60 | 432.57 | Blue starlight | (0.18, 0.36, 1) × 0.84 |
| hst_17882_02_wfc3_uvis_f502n_ifiv02_drc.fits | 2000 | 500.96 | [O III] | (0.03, 0.59, 1) × 0.93 |
| hst_17882_02_wfc3_uvis_f656n_ifiv02_drc.fits | 1600 | 656.14 | H-alpha | (1, 0.535, 0.05) × 0.84 |
| hst_17882_02_wfc3_uvis_f658n_ifiv02_drc.fits | 700 | 658.40 | [N II] | (1, 0.065, 0.024) × 0.60 |
| hst_17882_02_wfc3_uvis_f814w_ifiv02_drc.fits | 60 | 803.42 | Red and near-infrared starlight | (1, 0.40, 0.22) × 0.83 |

## Build

From the workshop root run 'python -I tools/combine_crescent_edge.py --layers' with the files in 'objects/crescent-edge/hubble/src-images/'. Add '--reuse' to use the cleaned cache. The master under 'hubble/out/' is 'hubble-5-filters.png'. The five 16-bit display layers and their quarter-size blur maps under 'layers/' reproduce the master within one 8-bit step. The layers share a compact stellar component based on agreement between the two continuum exposures. They are unsuitable for photometry.

The crop stays on one detector away from the chip gap. We register to F656N with 27 to 35 star matches per band. We suppress isolated detector hits, check suspect nitrogen tracks against nearby H-alpha structure, smooth faint gas more strongly than bright ridges and stretch the bands separately. Requiring both wide filters to support a star limits the streaks in the short exposures. This may lose faint stars and stars with extreme colours. A small rejected patch in F814W near (440, 1595) and one isolated pixel have no weight. Their local estimates use that band's neighbours. No detector strip is filled with another filter.

## Review

[ESA/Hubble opo0023a](https://esahubble.org/images/opo0023a/) by Brian D. Moore, Jeff Hester, Paul Scowen, Reginald Dufour and NASA/ESA shows the earlier WFPC2 data from a different framing. Oxygen traces the outer blue front in both, but that image includes sulfur in place of nitrogen. We found no press release from the same programme for a matching full-resolution comparison. This check is outstanding before video use. The file 'comparison.jpg' shows four native crops of our own image only.

The four passes addressed a dark ring around bright stars, noisy blue sky, single-exposure cosmic-ray streaks and finally contrast. Some blue mottling, residual specks and a saturated cyan halo remain. Fine gas structure is soft at 1.5×. Start with the whole frame and follow the blue ridge from (1000, 100) toward (2200, 1200). The bright diffraction pattern near (3100, 1300) works best in the wide shot. Stick to about 1.1× for a hold. The 1.5× push from (60, 180) is a short cutaway only. Checked whole and push-in 4K stills, native crops and layer samples. Motion remains untested.

Data: Hubble, programme 17882 (PI Christopher Britt), from MAST/STScI. Processing: Mind Margins.
