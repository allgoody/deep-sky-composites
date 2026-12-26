# ESO 300-16

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [eso-300-16-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.49.0/eso-300-16-hubble-layers.zip) (26 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This 3,276 × 2,412 px view shows the diffuse galaxy, a compact blue knot and numerous background galaxies. The [ESA/Hubble comparison](https://esahubble.org/images/potw2334a/) is credited to ESA/Hubble & NASA, R. Tully. It served only as a visual reference.

## Observations

The two Hubble ACS/WFC science mosaics from MAST come from programme 15922 visit 18, 16 February 2020. F606W and F814W each integrate 760 seconds. The 0.05 arcsecond grid places north 92.4° left of vertical. Centroids of 149 common features refine the registration against F814W to a median residual of 0.11 pixel. A 24-column trim on the right removes two unsupported samples. Both bands have positive exposure weight across the retained field.

## Rendering

F606W supplies the cool tones and F814W the warmer ones. Green blends these signals. A smooth estimate of the faint background combines with fine detail weighted by agreement between the two bands. The display compresses bright sources and suppresses colour noise in faint regions. Weak stars may be attenuated.

White in each mask marks same-filter median replacements for isolated outliers and low-weight defects. Exposure depth falls along the nearly horizontal detector boundary near the upper stars. Some specks remain there. The two grayscale layers retain the input signals with a display stretch. Use the science arrays for measurements.

Restore the two FITS products and their ledgers under `objects/eso-300-16/hubble/src-images/` and run `python -I tools/combine_week2_263_267.py 263 --stage --force --render --export` from the workshop root.
