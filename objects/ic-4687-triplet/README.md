# IC 4687 triplet

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-4687-triplet-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.25.0/ic-4687-triplet-hubble-layers.zip) (43 MB). Each grayscale layer shows one stretched filter on the master image grid.

A faint hooked tail rises to the left of IC 4687. IC 4686 is the small, bright galaxy just to its right. A dark dust lane cuts across IC 4689 at the right edge. All three are in the common Hubble footprint. The 3514 × 3514 view spans 2.92 arcminutes on each side at 0.0498 arcseconds per pixel. North is 82.1° left of vertical.

## Hubble archive data

Five MAST products total 1,873,388,160 bytes. Programme 10592 visit 68, PI Aaron Evans, used ACS/WFC on 8 April 2006. Programme 15649 visit 17, PI Rupali Chandar, used WFC3/UVIS on 20 March 2020.

| FITS product | Seconds | Display colour |
|---|---:|---|
| hst_15649_17_wfc3_uvis_f275w_idy417_drc.fits | 2100 | blue |
| hst_10592_68_acs_wfc_f435w_j9cv68_drc.fits | 1425 | blue and green |
| hst_15649_17_wfc3_uvis_f555w_idy417_drc.fits | 1500 | green |
| hst_15649_17_wfc3_uvis_f665n_idy417_drc.fits | 1500 | red |
| hst_10592_68_acs_wfc_f814w_j9cv68_drc.fits | 830 | red and green |

## Processing and coverage

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_ic4687_laptop.py --layers

The hubble/out directory contains hubble-5-filters.png in 16-bit RGB, preview.jpg and five stretched 16-bit grayscale images in layers/. The reference JPEG and SHA-256 ledger are in hubble/src-images/.

The script aligns the weighted drizzled frames to the published sky position and orientation. The two ACS bands cover the full square. Their median residual separation was 0.08 pixels across 513 matched peaks. For WFC3, comparison of compact structures within the galaxies against F435W led to a 0.46-pixel correction along the vertical axis.

Each UVIS product covers about 77.6% of the square. All three galaxy centres are inside. UVIS signal tapers at the perimeter and is zero where data are absent. The corners use the two measured ACS exposures alone. The layer files preserve those blank UVIS corners. Rejected samples inside ACS were confined to groups of at most eight pixels. Only same-filter neighbours supply interpolated values.

The script detects sharp particle hits by comparing the available measurements. It uses stricter thresholds across the single-exposure chip joins. The two most conspicuous tilted charge trails are reduced from the adjoining columns. The UVIS contribution is limited near positions where foreground stars have moved since 2006. A noise-dependent smoothing step protects brighter knots. An inverse hyperbolic sine curve with soft highlights compresses the dynamic range. Relative band strengths set the hue, with reduced saturation around bright stars.

## Comparison

The [ESA/Hubble release heic0810ca](https://esahubble.org/images/heic0810ca/) uses F435W and F814W with their average for green. The workshop version adds the three later filters where observed. The main body shows more blue and pink knots and stronger dust contrast. The faint curl is easiest to see on a dark display. Faint residual charge traces, shifts in individual stars and isolated hits near detector joins can remain. For motion, favour the central interaction and avoid tight pushes on foreground stars. Motion remains untested.

Hubble science data through MAST/STScI. Workshop processing by Mind Margins.

Reference credit — NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University).
