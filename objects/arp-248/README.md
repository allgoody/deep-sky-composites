# Arp 248 - Two members of Wild's Triplet

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble-ps1):** release file [arp-248-hubble-ps1-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.9.0/arp-248-hubble-ps1-layers.zip) (33 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

**Hubble + Pan-STARRS1 hybrid** · `hubble-ps1-5-filters.png` · 3520 × 3890 px · 0.05 arcsec per pixel · north 33.3° right of up.

A tidal bridge crosses the field between two spirals in Virgo. The orange, nearly edge-on galaxy below the bridge is an unrelated background spiral. This frame shows two members of the triplet.

## Observations

The single Hubble filter supplies the brightness and fine structure. Four ground-based survey bands supply the colour. Sky positions are registered to the [ESA/Hubble reference](https://esahubble.org/images/potw2244a/). All brightness and colour values in the master come from the five science products.

* NASA/ESA Hubble, ACS/WFC, programme [15446](https://www.stsci.edu/cgi-bin/get-proposal-info?id=15446), PI Julianne Dalcanton, visit 67, 2021-02-23. [MAST drizzled science and weight product](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15446_67_acs_wfc_f606w_jdrz67_drc.fits) `hst_15446_67_acs_wfc_f606w_jdrz67_drc.fits`.
* Pan-STARRS1, GPC1. STScI [FITS cutout service](https://outerspace.stsci.edu/spaces/PANSTARRS/pages/298812251/PS1%2BImage%2BCutout%2BService), native 0.25 arcsec per pixel, 1400 × 1400 pixels around RA 176.67°, Dec −3.8525°. Products `rings.v3.skycell.1276.003.stk.{g,r,i,z}.unconv.fits` in the `/rings.v3.skycell/1276/003/` directory. Dates are the stacks' MJD-OBS converted to UTC calendar dates. Each stack combines multiple observations. Exposure values come from EXPTIME. Archive metadata checked 2026-12-18.

| Band | Date | Seconds | Wavelength | Light recorded | Display |
|---|---|---:|---:|---|---|
| PS1 g | 2011-11-21 | 724 | 487 nm | Blue continuum, young stellar groups | Blue |
| ACS F606W | 2021-02-23 | 780 | 592 nm | Broad visible continuum and emission lines | White luminance |
| PS1 r | 2012-05-27 | 804 | 622 nm | Red continuum and H-alpha | Green-cyan |
| PS1 i | 2013-04-08 | 983 | 755 nm | Far-red stellar light | Orange |
| PS1 z | 2012-12-01 | 780 | 868 nm | Near-infrared stellar light | Red |

[PS1 mean wavelengths](https://outerspace.stsci.edu/spaces/PANSTARRS/pages/298812303/PS1%2BFilter%2Bproperties) and ACS pivot wavelength. The colours are a display mapping. Individual bands do not isolate particular stellar populations.

## Processing

Run in the composites-lab root on Windows with Python, Requests, Astropy, NumPy, OpenCV, Pillow and the Segoe UI font.

```
python -I tools/fetch_arp248.py
python -I tools/combine_arp248.py --layers
```

The build subtracts the sky, registers the images by world coordinates and feature matches, then trims the edges. It uses ACS weights and local outliers to flag defects. It estimates the transverse profile of three narrow parallel streaks in sky regions and subtracts it from ACS. Small holes are interpolated within each affected band. Multiscale smoothing controls noise in the faint bridge. The PS1 stacks are scaled for display and smoothed more in faint regions. Their relative strengths set the hue, with reduced saturation at low signal. An asinh stretch, local contrast and a soft highlight roll-off preserve the bright centres.

The five 16-bit greyscale PNGs in `hubble-ps1/out/layers/` share the final grid. The JSON records the display colours, weights and reconstruction function. The build reopens all five files and checks the rebuilt RGB image pixel for pixel against the saved master.

## Comparison and limits

Compared at native size with [potw2244a](https://esahubble.org/images/potw2244a/), credited to ESA/Hubble & NASA, Dark Energy Survey/DOE/FNAL/DECam/CTIO/NOIRLab/NSF/AURA, J. Dalcanton. That release credits the Dark Energy Survey. Here the colour comes from Pan-STARRS1. Both nuclei, the blue knots along the tidal bridge and the dust lane in the background spiral line up. Our upper centre is more golden and the lower arms more cyan. The reference has finer colour separation and a smoother bridge.

At 100%, faint dark flecks and grain remain in the bridge, with a slight diagonal streak near the upper spiral and uneven noise near the ACS chip gap. Defect rejection may soften compact sources. Survey seeing blends adjacent knots and some faint background sources are nearly grey. The lower tail leaves the frame. Use for display only.

A camera move can follow the upper nucleus (837, 951) through the blue knots (1550, 1370) to the lower nucleus (2810, 3310), passing the edge-on spiral (1990, 2740). Coordinates start at the upper left. A full-height fit in a 2160-line frame allows **1.8×** before native sampling. A 3840-pixel-wide fill already needs 9% enlargement. Avoid a further push for that framing.

## Credit and data use

Data: NASA/ESA Hubble, programme 15446 (PI Julianne Dalcanton), from MAST/STScI. Colour data: Pan-STARRS1 Surveys via STScI. Processing: Mind Margins.

We acknowledge the [Pan-STARRS1 survey and public archive contributors listed by MAST](https://archive.stsci.edu/publishing/mission-acknowledgements), including the University of Hawaiʻi Institute for Astronomy, Pan-STARRS Project Office, Max Planck Society and its Heidelberg and Garching institutes, Johns Hopkins, Durham, Edinburgh, Queen’s University Belfast, Harvard-Smithsonian CfA, Las Cumbres Observatory, National Central University of Taiwan, STScI, NASA Planetary Science Division (NNX08AR22G), NSF (AST-1238877), University of Maryland, ELTE, Los Alamos National Laboratory and the Gordon and Betty Moore Foundation.

Survey and processing references: [Chambers et al. 2016](https://arxiv.org/abs/1612.05560) and [Waters et al. 2016](https://arxiv.org/abs/1612.05245). [MAST data-use guidance](https://archive.stsci.edu/publishing/data-use) applies to the source observations. Our CC0 dedication covers our processing only.

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Pan-STARRS1 Surveys, from MAST/STScI; NASA/ESA Hubble Space Telescope, from MAST/STScI. Processing: Mind Margins.
