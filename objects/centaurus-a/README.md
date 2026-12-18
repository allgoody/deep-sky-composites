# Centaurus A (NGC 5128) — the dust lane

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [centaurus-a-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.11.0/centaurus-a-hubble-layers.zip) (78 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The dark clouds cut diagonally across this close view of Centaurus A. Near the upper left, the reddened light of the central region shines through the dust. Groups of young blue stars sit alongside pink knots of glowing gas.

`hubble-7-filters.png` is a 3840 × 3980 pixel WFC3/UVIS composite at approximately 0.0396 arcseconds per pixel. North is 69.1° right of vertical. The frame covers about 2.54 × 2.63 arcminutes within the galaxy.

Data: NASA/ESA Hubble Space Telescope, WFC3/UVIS, programme 11360 (PI Robert O’Connell), from MAST/STScI. Processing: Mind Margins.

## Archive observations

Checked the public MAST visit products and their FITS headers on 2026-12-18. Visit ra was taken on 2010-07-17 and rc on 2010-07-06. Each product combines the calibrated visit exposures. The local FITS subsets retain the complete primary header, SCI and WHT extensions, about 1.78 GB in total.

| MAST product | Seconds | Light represented | Display RGB | Level |
|---|---:|---|---|---:|
| `hst_11360_ra_wfc3_uvis_f438w_ib6wra_drc.fits` | 1605 | Blue starlight | 0.13, 0.23, 1 | 0.82 |
| `hst_11360_rc_wfc3_uvis_f487n_ib6wrc_drc.fits` | 2700 | Hydrogen Hβ | 0.02, 0.29, 1 | 0.355 |
| `hst_11360_rc_wfc3_uvis_f502n_ib6wrc_drc.fits` | 2700 | Doubly ionised oxygen | 0.04, 0.98, 0.78 | 0.145 |
| `hst_11360_rc_wfc3_uvis_f547m_ib6wrc_drc.fits` | 1250 | Green starlight | 0.27, 1, 0.135 | 0.617 |
| `hst_11360_rc_wfc3_uvis_f657n_ib6wrc_drc.fits` | 1560 | Hydrogen Hα and ionised nitrogen | 1, 0.18, 0.01 | 0.56 |
| `hst_11360_ra_wfc3_uvis_f673n_ib6wra_drc.fits` | 1730 | Ionised sulphur | 1, 0.19, 0.04 | 0.16 |
| `hst_11360_rc_wfc3_uvis_f814w_ib6wrc_drc.fits` | 1240 | Red and near-infrared starlight | 1, 0.262, 0.133 | 0.755 |

## Build

Run from the workshop root.

```
python -I tools/fetch_centaurus_a.py
python -I tools/combine_centaurus_a.py --layers
```

With a complete cache, add `--reuse` to skip registration and cleaning. The output folder is `objects/centaurus-a/hubble/out/`. The reconstruction recipe uses the seven stretched 16-bit grey images in `layers/`. The builder verifies pixel equality after reading them back.

The F814W image establishes the framing against the Hubble release. The other six filters use F814W as their registration reference. Median residuals range from 0.22 to 0.30 pixels. A crop removes 93 or 94 pixels per side and 97 pixels at top and bottom from the release framing. The processing removes isolated cosmic rays, subtracts a measured diagonal trail profile in F438W and interpolates across saturated detector columns from adjacent pixels of the same filter.

For each narrow filter, a linear interpolation of the flanking continuum filters in calibrated flux density estimates the starlight. Smoothing and a low-signal threshold reduce noise after subtraction. All colours come from adding the seven fixed-colour layers after inverse hyperbolic sine stretches. The resulting line layers are illustrative. They cannot provide quantitative fluxes because faint emission is suppressed and the stellar profiles vary by filter.

## Comparison and limitations

Compared with [ESA/Hubble heic1110a](https://esahubble.org/images/heic1110a/) in matching framing and at full size. Reference credit: NASA, ESA, and the Hubble Heritage (STScI/AURA)-ESA/Hubble Collaboration. Acknowledgment: R. O’Connell (University of Virginia) and the WFC3 Scientific Oversight Committee.

The branching dust lanes, pink associations and blue clusters agree with the release. Our dust has stronger local contrast and less colour grain. Some mottling remains across the diffuse light and there are coloured fringes around the two saturated foreground stars. Their cores and diffraction spikes are unsuitable for close inspection. Faint residuals of the blue trail may remain across the lower third.

## Framing for UHD

Coordinates start at the upper left. The central dust near (395, 925), the blue ridge at (1810, 765) and the glowing complex at (3027, 1778) are useful stops. The full width fits UHD at native sampling. For a sustained close view, limit the enlargement to 1.5 screen pixels per source pixel. This corresponds to 2.76× from a view fitted to the full height. Judged from stills only.
