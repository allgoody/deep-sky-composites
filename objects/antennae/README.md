# Antennae Galaxies (NGC 4038 and NGC 4039)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `antennae-hubble-layers.zip` (69 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

This view centres on the two interacting galaxies, their dust lanes and compact star-forming regions. The long tidal tails extend beyond the frame. The master `hubble-4-filters.png` is 3840 × 3800 pixels at approximately 0.050 arcsec per pixel, or 3.20 × 3.17 arcminutes. North points about 30.6° right of vertical.

## Orbit — 4K portrait film

[Download Antennae-Orbit-4K.mp4](https://raw.githubusercontent.com/allgoody/deep-sky-composites/main/objects/antennae/Antennae-Orbit-4K.mp4) · [View file on GitHub](Antennae-Orbit-4K.mp4)

60 seconds · 2160 × 3840 (9:16) · 30 fps · H.264 with stereo AAC · 102 MB

The camera rolls 86° as it approaches the pair. Follow the dark bridge between the two bright nuclei and the pink knots of star formation along its edge. The soundtrack, *Orbit*, was composed for this film.

The galaxies come from the [four-filter Hubble composite](hubble-4-filters.png). The film adds simulated foreground stars and clusters at different distances to create parallax. The depth and camera motion are artistic choices. The turn represents the camera rolling, not a time-lapse of the galaxies moving. The still image and filter layers contain no added stars.

## Night Crossing — a flight into the Antennae

[Download the 4K film](https://github.com/allgoody/deep-sky-composites/releases/download/antennae-night-crossing/Antennae-Night-Crossing-4K.mp4) · [Watch the smaller 720p copy](https://raw.githubusercontent.com/allgoody/deep-sky-composites/main/objects/antennae/Antennae-Night-Crossing-720p.mp4) · [View file on GitHub](Antennae-Night-Crossing-720p.mp4)

60 seconds · 2160 × 3840 (9:16) · 30 fps · H.264 with stereo AAC

The flight begins with both galaxies in view, then dips toward the upper disc and follows a dust lane into a pink stellar nursery. Three close encounters reveal textured stellar surfaces and glowing coronae. Listen for a high note at each pass, around 25, 38 and 46 seconds. The piano settles as the camera rises toward the companion galaxy. Mind Margins created the film and its original score, *Night Crossing*.

The [Hubble composite](hubble-4-filters.png) supplies the projected colours and structure. The flight is an artistic reconstruction. The discs' depth, individual stars, molecular clouds and lighting are simulated. Stellar sizes and travel times are exaggerated for the film. The observations below describe the source image.

## Observations

NASA/ESA Hubble Space Telescope, ACS/WFC, programme 10188, visit 10, PI Brad C. Whitmore. All four observation dates are 21 July 2004. MAST TAP ObsPointing and HAP-SVM FITS headers checked 18 December 2026. Recorded wavelengths are PHOTPLAM pivot values. The drizzled science planes are in electrons per second.

| MAST product | nm | Seconds | Signal | Display RGB × level |
| --- | ---: | ---: | --- | --- |
| hst_10188_10_acs_wfc_f435w_j91k10_drc.fits | 432.92 | 2192 | Blue starlight | (0.035, 0.10, 1) × 0.995 |
| hst_10188_10_acs_wfc_f550m_j91k10_drc.fits | 558.13 | 2544 | Visible starlight | (0.135, 0.93, 0.092) × 0.89 |
| hst_10188_10_acs_wfc_f658n_j91k10_drc.fits | 658.40 | 2300 | H-alpha and [N II] with approximate continuum removal | (1, 0.12, 0.19) × 0.305 |
| hst_10188_10_acs_wfc_f814w_j91k10_drc.fits | 804.75 | 1680 | Near-infrared starlight | (1, 0.18, 0.012) × 0.975 |

## Processing

Run from the workshop root.

```
python -I tools/fetch_antennae.py
python -I tools/combine_antennae.py --layers
```

The four science files total 1,638,596,160 bytes. The reference JPEG is 6,244,965 bytes. Add `--reuse` to the combine command to read existing registered arrays from `objects/antennae/hubble/out/`. The reconstruction recipe under `out/layers/` accompanies four 16-bit display layers and their reduced blur maps.

We project the data onto the reference sky grid, refine the projection using compact sources, and trim 36 pixels at left and 40 at top. The blue frame matched 2756 sources with a median residual of 0.18 pixel. The other bands register to blue within 0.13–0.25 pixel median. The archive's overlapping exposures cover the inter-chip gap. Isolated missing samples affect 93, 0, 95 and 97 pixels in wavelength order. No connected hole exceeds seven pixels. Each estimate uses neighbouring data in the same band.

We estimate the sky from the darkest 1% of block medians, convert count rates to flux-density units using PHOTFLAM and suppress sharp positive outliers lacking another-band counterpart. Noise smoothing decreases with increasing local signal. Subtracting the average of F550M and F814W estimates the F658N continuum. Each band has its own asinh stretch before addition, local contrast and highlight compression. These are display layers. Use the FITS files for photometry.

## Reference and limitations

[ESA/Hubble heic0615a](https://esahubble.org/images/heic0615a/) uses the same four filters. Credit to NASA, ESA, and the Hubble Heritage Team (STScI/AURA)–ESA/Hubble Collaboration, with acknowledgement to B. Whitmore (STScI) and James Long (ESA/Hubble). Its metadata and source positions establish the frame. All display colour comes from the archive exposures.

The nuclei, dark bridge and blue cluster complexes agree in position. Four display trials reduced a yellow cast, balanced the emission knots and restored the dark lanes. The final image has darker sky, stronger local contrast around dust and brighter white patches in the most active regions. Some fine core structure washes out. Native crops show fine coloured grain and occasional thin detector streaks. A dim greenish streak enters the right edge near y = 1010 where F814W weight drops. Avoid a tight shot there. No continuous central chip gap is visible in the 4K checks. Rebuilding the master from its four 16-bit display layers and blur maps matched every 8-bit channel value.

## Camera

Coordinates start at the upper left. Follow the northern nucleus near (2360, 1080) across the dusty overlap and pink knots at (1300, 1430) to the southern nucleus at (1580, 2140). The whole-field 4K check fits the height with side margins. A native 3840 × 2160 crop from y = 390 covers both nuclei. The 1.5× check starts at (810, 860) with a 2560 × 1440 crop. Prefer the native crop for a hold. At 1.5× the grain and softness become noticeable, especially around the brightest clusters. These checks cover still frames only.

Data: Hubble, programme 10188 (PI Brad C. Whitmore), from MAST/STScI. Processing: Mind Margins.
