# IRAS 18090+0130

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [iras-18090-0130-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.48.0/iras-18090-0130-hubble-layers.zip) (57 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a detail and an alternate retaining the foreground star trails.

A tidal extension curves between the two galaxies. A dust lane runs along the left side of the brighter spiral on the right. The 950 × 790 px detail shows this spiral at the same sampling as the master.

## Observations

Two Hubble ACS/WFC science mosaics from MAST programme 10592 visit 67 cover this 2,784 × 2,784 px field. Hubble observed F435W for 1,260 seconds and F814W for 720 seconds on 30 March 2006. North points 176.1° right of vertical. The registered grid uses the science images’ world coordinates at 0.05 arcsecond per pixel. The median affine residual for 189 matched sources was 0.025 pixel. Both filters have positive weight everywhere, with less depth along the detector join through the right-hand galaxy.

The [ESA/Hubble comparison](https://esahubble.org/images/heic0810bx/) is credited to NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). It served for visual checks only.

## Rendering and masks

F435W supplies blue and F814W supplies red. The green channel blends the two. The display smooths faint signal and colour, boosts fine brightness contrast, and uses an inverse hyperbolic sine stretch. White in the two filter masks marks local same-band median replacements for likely particle hits or low-weight defects. Some faint sources can be attenuated. The stretched grayscale layers retain the original registered signals. The field still contains a few residual specks.

Two saturated foreground stars below the galaxies show excess charge along their horizontal diffraction spikes. The primary reduces this excess in F814W using estimates from neighbouring rows 5–7 pixels away on each side. The adjustment tapers near the saturated cores and leaves the blue signal alone. It affects 1,911 samples (0.0247% of the field), marked white in `charge-trails.png` before display filtering. The estimates can change the spikes’ colour and cannot restore lost detail. The 2,784 × 2,784 px alternate `unrepaired-stars.png` retains both trails with identical outlier filtering. Use the science arrays for measurements.

Restore the two FITS products and their ledgers under `objects/iras-18090-0130/hubble/src-images/` and run `python -I tools/combine_week2_259_261.py 261 --stage --force --render --export` from the workshop root. Run again with `261 --render --raw` for the alternate.
