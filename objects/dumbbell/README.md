# Dumbbell Nebula (M27) — knots in the inner shell

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [dumbbell-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.15.0/dumbbell-hubble-layers.zip) (33 MB). Each grayscale layer shows one stretched filter on the master image grid.

Dark knots and slender tails cross blue oxygen emission and a ridge of brighter, warmer gas. This is a close-up of the inner shell of NGC 6853, a planetary nebula in Vulpecula.

## Frame and observations

The 2756 × 1638 pixel master spans about 125.6 × 74.6 arcseconds at 0.04556 arcseconds per output pixel. North points about 14.2 degrees right of vertical. The field crosses two WFPC2 wide chips with native sampling close to 0.1 arcseconds per pixel. The fine sampling of the archive grid does not increase the telescope's resolution.

Hubble WFPC2, programme 8726, visit 02, observed on 19 November 2001 UTC. All five images are public Hubble Advanced Products single-visit mosaics from MAST.

| Filter | Principal signal | Display colour | Exposure | Archive product |
| --- | --- | --- | ---: | --- |
| F502N | [O III] | blue | 1000 s | `hst_8726_02_wfpc2_pc_f502n_u62p02_drz.fits` |
| F547M | Stellar continuum | green | 800 s | `hst_8726_02_wfpc2_pc_f547m_u62p02_drz.fits` |
| F656N | Hydrogen alpha | yellow | 2000 s | `hst_8726_02_wfpc2_pc_f656n_u62p02_drz.fits` |
| F658N | [N II] | orange | 2400 s | `hst_8726_02_wfpc2_pc_f658n_u62p02_drz.fits` |
| F673N | [S II] | red | 2400 s | `hst_8726_02_wfpc2_pc_f673n_u62p02_drz.fits` |

## Processing and comparison

Run `python -I tools/combine_dumbbell.py --layers` from the workshop root. The frame uses a geometric fit to 181 common stars in the [Hubble reference image](https://esahubble.org/images/opo0306a/). All colour and detail come from the five measured science planes. Filter-specific scale and stellar offsets correct the registration, including a displacement of about 25 output pixels in F502N. A local response estimate across the chip boundary reduces the detector step. Low-weight defects are interpolated from their immediate surroundings. Compact outliers are rejected before adaptive smoothing and separate inverse hyperbolic sine stretches. The five 16-bit grayscale layers are display contributions before colour mixing, local contrast and highlight compression.

The dark knots against the blue gas, warm diagonal ridge and bright lower right complex match the reference. This version has deeper blue shadows, stronger local contrast and a darker right edge. Some grain remains on diffuse gas. At high magnification the corrected join near x = 1224 may look slightly softer than neighbouring regions. A few residual coloured specks are possible. The field is full of emission, so the display black levels are relative and unsuitable for photometry.

For a camera move, follow the dark knots near (940, 810) toward the warm complex near (2000, 1300). Pixel positions are from top left. Hold the full field near 1.3 screen pixels per output pixel and keep any short push below 1.8.

Data: NASA/ESA Hubble Space Telescope, programme 8726 (PI C. Robert O'Dell), from MAST/STScI. Processing: Mind Margins.
