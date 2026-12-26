# WHL0137−08 and the Sunrise Arc

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [whl0137-08-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.44.0/whl0137-08-webb-layers.zip) (257 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. The measured-only alternate marks samples without retained support in black. The ZIP includes a close-up.

A group of pale galaxies lies below the conspicuous foreground star and its diffraction spikes. The cluster bends light from more distant galaxies into arcs. The 710 × 710 detail follows the Sunrise Arc in the lower right, below the diagonal spike. This crop uses the same sampling and stretch as the full field.

## Observations

JWST NIRCam programme 2282, observation 010, 30 July 2022. The eight public level-3 mosaics were retrieved from MAST. The [ESA/Webb comparison](https://esawebb.org/images/sunrisearc1/) is credited to NASA, ESA, CSA, D. Coe (AURA/STScI for ESA) and Z. Levay. The published JPEG was used to check presentation and alignment. All intensities in the composite come from the science arrays.

The field spans 4,168 × 4,246 pixels at 0.03123 arcseconds per pixel. North points 17.2° left of vertical. The short-wave products provide the finer sampling. The longer-wave products are resampled from approximately twice that pixel pitch. F090W, F115W and F150W supply mostly blue. F200W and F277W contribute cyan and green. F356W, F410M and F444W provide yellow through red. All eight filters measure infrared light.

## Processing and coverage

The recipe reprojects each intensity plane with its weight map. For the four shorter bands it estimates detector column offsets from robust medians. A change in background at a half-depth boundary beside the bright foreground star is estimated from paired strips, smoothed along the boundary and tapered. A coarse sky grid, signal-dependent smoothing, nonlinear colour mixing and highlight compression bring out faint galaxies. The broad sky model can attenuate faint extended light. Uneven background and colour remain near the star and detector boundaries.

White in each mask indicates positive exposure support. Each 16-bit grayscale layer is zero outside its filter's support. A total of 374 pixels (0.0021% of the field) lack at least one band. For display, the primary estimates these samples from nearby pixels of the same filter. The measured-only alternate blacks out exactly those positions. Stellar saturation limits the bright cores. Use the original calibrated products for measurements.

Restore the eight inputs identified by the checksum and provenance ledgers under `webb/src-images/`, place the comparison JPEG there as `official.jpg` and run `python -I tools/combine_week2_209_231.py 209 --stage --render --export` from the workshop root.
