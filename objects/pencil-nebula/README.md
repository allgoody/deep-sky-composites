# Pencil Nebula (NGC 2736) in the Vela supernova remnant

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `pencil-nebula-hubble-layers.zip` (81 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Review candidate** `hubble/out/hubble-5-filters.png`, 3840 × 3800 pixels at 0.050 arcsec per pixel, 192 × 190 arcsec. North lies about 5 degrees left of vertical and east points left and slightly down.

Data: Hubble, programme 9698 (PI Keith Noll), from MAST/STScI. Processing: Mind Margins.

## Exposures and display colours

Hubble ACS/WFC, 21 October 2002. Checked 17 December 2026 against the cached MAST survey and calibrated DRC headers. The seven input products in `hubble/src-images/` total 1,790,447,040 bytes. No new downloads.

| Filter | Signal | Exposure | Colour (RGB coefficients) | Level |
| --- | --- | ---: | --- | ---: |
| F435W | Blue continuum and stars | 700 s | Blue (0.10, 0.28, 1) | 0.21 |
| F502N | [O III] | 2200 s | Cyan (0.08, 0.82, 1) | 0.57 |
| F555W | Visible continuum, stars and line emission | 700 s | Green (0.30, 1, 0.42) | 0.24 |
| F658N | Hα and [N II] | 3 × 1400 s | Orange-red (1, 0.328, 0.18) | 0.79 |
| F775W | Far-red continuum and stars | 700 s | Red (1, 0.12, 0.04) | 0.21 |

```text
hst_9698_01_acs_wfc_f435w_j8ko01_drc.fits
hst_9698_01_acs_wfc_f658n_j8ko01_drc.fits
hst_9698_02_acs_wfc_f555w_j8ko02_drc.fits
hst_9698_02_acs_wfc_f658n_j8ko02_drc.fits
hst_9698_03_acs_wfc_f658n_j8ko03_drc.fits
hst_9698_03_acs_wfc_f775w_j8ko03_drc.fits
hst_9698_04_acs_wfc_f502n_j8ko04_drc.fits
```

## Rebuild

Run `python -I tools/combine_pencil.py --layers` from the lab root. Add `--reuse` only if the aligned arrays in `hubble/out/` are current. Five 16-bit greyscale PNGs, their 480 × 475 blurs and the JSON recipe go into `hubble/out/layers/`.

The script aligns visits by WCS and uses field stars to match the published framing, trimming the shallow borders. The three F658N visits combine by median. Low-weight detector strips are vulnerable to cosmic rays. The script interpolates affected pixels within the same filter and restores compact sources at the join where four bands agree, including F775W. It interpolates the saturation trail away from the core in three filters and subtracts the measured radial excess of the F775W reflection below the star. Compact highlights are compressed before adaptive smoothing and an asinh stretch. The final mix uses local contrast, saturation and a highlight roll-off. All colour comes from the five measured channels.

## Comparison and use

Reference [Hubble Heritage opo0316a](https://esahubble.org/images/opo0316a/), NASA/ESA and The Hubble Heritage Team (STScI/AURA). The cached 3289 × 3252 JPEG (4,150,782 bytes) provides the framing and visual comparison only. In `compare.jpg`, `compare-full.jpg` and `crops.jpg` our version is on the left. The reference is resampled to our scale. The shock fronts and arcs line up. Our darker background separates the cyan oxygen fronts from the copper-red filaments more strongly than the pale published mix.

The saturated star at (2398, 2572) has a soft halo and interrupted horizontal spikes. The trail correction can soften detail nearby. Faint stars can be lost at the detector join around x = 1940, and a few bright specks and colour variations may survive. Avoid lingering over these regions. This rendition is for display, unsuitable for photometry.

Coordinates start at the upper left. Follow the main diagonal through (1150, 1440) toward the lower centre or pan from the curls at (2810, 2240) to the arc at (3410, 2260). The whole frame fits a 4K screen with side margins (`whole-4k.png`). Prefer a native 3840 × 2160 crop for holds (`native-4k.png`). A 2560 × 1440 crop enlarged 1.5× is the upper limit for a brief move (`push-4k.png`). Grain and softer stars become clearer here. `checks.jpg` shows samples from those three frames in that order. Still frames only, motion untested.
