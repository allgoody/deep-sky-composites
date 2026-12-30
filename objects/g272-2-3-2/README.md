# G272.2−3.2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [g272-2-3-2-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.105.0/g272-2-3-2-chandra-layers.zip) (51 MB). 7 grayscale layers, 3 masks, measured-only control, source checksums and processing notes. Includes a [2,600 × 2,530 px X-rays from ACIS and XMM-Newton](auxiliary/chandra-only.png).

`chandra-multi.png` • 2600 × 2530 px • RGB16 • 0.492″ per pixel. All full-frame images share this grid.

Chandra ACIS-I chips 0–3 provide the principal X-ray structure. Separate off-axis ACIS-S detector footprints are excluded because they have different backgrounds. The orange-to-magenta shift traces the spatially smoothed hard-band strength in the ACIS field. The cooler magenta palette continues where only broad-band XMM measurements are available. The supporting `chandra-only.png` contains both X-ray observatories and omits the stars from DECaPS2.

ESA XMM-Newton EPIC observation 0112930101 contributes exposure-normalized broad-band brightness across chip gaps and beyond the ACIS-I edges. The blend fades toward the outer XMM field where exposure is low. The archive background model also contains diffuse remnant structure, so this display uses an empirical sky level from the surrounding field. The XMM mask marks 23,664 samples lacking reliable support. The white `xmm-used` mask covers 2,949,301 positions with nonzero mixing weight, including sky below the display threshold. No colour-resolved Chandra measurements are inferred there. Bright point sources may appear broader in XMM-dominated areas.

The registered star field comes from DECaPS2 g, r and i survey images via the Legacy Surveys viewer. Credit NOIRLab, CTIO, DECam and the [Legacy Surveys](https://www.legacysurvey.org/acknowledgment/). The 0.56″ survey cutout is finite throughout and no separate weight plane was supplied. Saturated stars can show residual halos. The registration of the north-up comparison uses 1,490 matched stellar features. The two images use different sky thresholds and X-ray colour assignments.

## Measurements and controls

NASA/CXC Chandra ACIS ObsID 9147 (2008-08-26, 41.64 ks), 10572 (2008-08-27, 22.83 ks). The event WCS and chip good-time intervals set the positions and time selection. Energy intervals in eV are 400–1100, 1100–1700, 1700–6000 with exclusive upper limits. Counts within the displayed field are 47,432, 54,977, 59,538. The exposure image estimates geometric coverage from detector occupancy, dither and chip live time. It omits effective-area, PSF and vignetting corrections. The white ACIS mask marks 2,220,095 positions with zero geometric exposure. The measured-only control shows unsmoothed counts scaled logarithmically per channel. Separate intensity layers use independent display stretches. Treat colours and brightness as display choices.

## Comparison and reproduction

[Published comparison](https://chandra.harvard.edu/photo/2025/fall/fall_g272.jpg) by NASA/CXC/SAO, NOIRLab/DECaPS2 and NASA/CXC/SAO/L. Frattare. The reference contributes no science pixels. See `processing.json` for hashes, display parameters and coverage. Restore the original input folders and SHA-256 ledgers under `objects/g272-2-3-2/chandra/src-images`. Keep `tools/week4_acis_geometry.py` alongside the recipe and run from the workshop root.

    python.exe -I tools/combine_week4_557_558_563.py 563 --prepare --force --project --optical --compute --export

See `image-dimensions.csv` for the individual image sizes.
