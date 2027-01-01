# Hickson Compact Group 59 · DS-353

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hickson-compact-group-59-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.64.0/hickson-compact-group-59-hubble-layers.zip) (95 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. The three 709 × 640 px Pan-STARRS1 layers supply lower-resolution coverage in the Hubble detector gap.

The 3,530 × 3,196 px RGB16 image uses Hubble ACS/WFC data over the group, with Pan-STARRS1 coverage across the ACS detector gap. The Hubble grid is 0.05 arcsec per pixel. The field is centred near 11h48m30.95s, +12°43′24.65″, north 65° left of vertical. Registration removes 13 columns on the right and two rows at the bottom of the comparison frame.

## Measurements

NASA/ESA Hubble programme 10787, PI Jane Charlton, observed HCG059-TARG1 on 21 November 2006. The MAST HAP single-visit mosaics from visit 15 use F435W (1,710 s, blue), F606W (1,230 s, green and a small red contribution) and F814W (1,065 s, red). Frames are reprojected in proportion to the recorded exposure weights. Using F814W as the anchor, F606W required a displacement close to 10 px, refined over 592 common features to 0.29 px median residual. F435W retained the WCS registration. Archive metadata and checksums were checked on 28 December 2026.

The gap in the Hubble field passes between the bright stellar spike and the central irregular galaxy. Of 11,281,880 grid positions, 167,684 lack reliable support in at least one Hubble band. Each unsupported sample has measured, lower-resolution coverage from [Pan-STARRS1 skycell 1633.012](https://ps1images.stsci.edu/cgi-bin/ps1filenames.py?ra=177.12895833333334&dec=12.7235138888888&filters=gri&type=stack). The g, r and i survey stacks integrate 586, 632 and 874 seconds. The code reverses the FITS asinh encoding, normalizes exposure and measures scale ratios on common areas. Registration residuals run from 0.38 to 0.50 PS1 pixels. The three 709 × 640 px survey layers show the coarser 0.25 arcsec sampling. An unsupported corner of the PS1 layers is outside the part used for the composite.

Each survey band contributes in the corresponding colour channel over the uncovered strip and fades to zero across an 11 px transition in the Hubble field. Seeing and passbands differ. Near the saturated star, a radial estimate limits the excess of the ground-based stellar halo over the ACS measurement. The PS1 contribution masks identify these lower-resolution areas. Bright column bleed is reduced by limiting the affected region to a multiple of the same-filter side columns. The saturated star's true peak is unavailable. The gap, residual stellar halo and softened transitions may remain visible in a close crop.

## Display and controls

Separate chip sky estimates, a global asinh tone curve and noise-dependent detail weighting preserve bright structures while reducing sky noise. Small isolated outliers without matching signals in adjacent filters receive a same-band median replacement. Each HST layer displays its own stretched data before cosmetic correction. White mask values denote unsupported ACS positions, outlier replacement, column-bleed treatment or PS1 contribution, as named. The measured-only control excludes PS1, leaves the ACS gap black and skips the outlier and bleed corrections. The master is for visual use. The foreground star and the blue knots are more prominent than in the [ESA/Hubble and NASA reference](https://esahubble.org/images/potw1004a/). The comparison JPEG supplies no science pixels.

The [Pan-STARRS1 Surveys and public science archive](https://archive.stsci.edu/panstarrs/) credit the Institute for Astronomy, University of Hawaiʻi, Pan-STARRS Project Office, Max Planck Society and its institutes for astronomy and extraterrestrial physics, Johns Hopkins University, Durham University, University of Edinburgh, Queen’s University Belfast, Harvard-Smithsonian Center for Astrophysics, Las Cumbres Observatory Global Telescope Network, National Central University of Taiwan, STScI, NASA (NNX08AR22G), NSF (AST-1238877), University of Maryland, Eötvös Loránd University and Los Alamos National Laboratory.

Restore the three ACS products and their ledgers to hubble/src-images and the survey stacks and ps1-provenance.json to its supplement subfolder. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_353_369_391.py 353 --stage --force --prepare --level --ps1 --render --export

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Pan-STARRS1 Surveys, from MAST/STScI; NASA/ESA Hubble Space Telescope, from MAST/STScI. Processing: Mind Margins.
