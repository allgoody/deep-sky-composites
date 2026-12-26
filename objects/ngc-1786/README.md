# NGC 1786

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1786-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.46.0/ngc-1786-hubble-layers.zip) (66 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks and an alternate retaining the original charge bleed and hits.

Hubble WFC3/UVIS programme 13435, visit 04, 13 June 2014. F336W (2030 s) and F438W (400 s) supply blue, the three filters contribute to green with F438W strongest, and F814W (100 s) supplies red. The three drizzled MAST products and observation IDs, URLs, sizes and SHA-256 digests are recorded in `hubble/src-images/provenance.json`.

Rebuild from the workshop root with `python -I tools/combine_ngc1786_laptop.py --reproject --export` after restoring the source files and reference. WCS registration and a small shared rotation and translation from matched stars retain 0.03962 arcsec sampling. The RGB16 master and three stretched layers span 3421 × 1885 pixels. Median stellar offsets relative to F438W are within 0.02 pixel on each axis. The stretch uses weight-normalised smoothing at two scales, per-filter asinh and tanh curves, and a blend of diffuse and resolved light that preserves contrast through the crowded core.

White in `masks/*-trail.png` marks the narrow charge bleed above and below the brightest saturated star. Only the affected strip was interpolated, using lateral medians from the same row and filter. The central saturated core remains uncertain. White in `*-hits.png` marks high positive residuals with no corresponding compact detections in either other band plus a one-pixel margin. Each uses its own local median. The F814W mask also includes a short single-band streak around (2082, 1110) corrected with neighbouring rows. These steps can affect real faint sources or leave small artefacts in crowded patches. Four very low-weight F438W samples in `F438W-weak.png` use the same filter’s weighted surroundings. The `unrepaired.png` alternate retains charge bleed and hits with identical stretching and weak-sample handling. These are display products.

[Published comparison](https://esahubble.org/images/potw2528a/) credited to ESA/Hubble & NASA, M. Monelli, with acknowledgement to M. H. Özsaraç. The published image supplies framing and comparison only.
