# Zw I 136 — Galactic soup

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [zw-i-136-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.45.0/zw-i-136-hubble-layers.zip) (23 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Hubble WFC3/UVIS programme 11643, visit 07. The three drizzled stacks from 22 July 2010 cover F336W (5988 s), F438W (5730 s) and F625W (2470 s). See `hubble/src-images/provenance.json` for MAST URLs, observation IDs, lengths and SHA-256 digests.

Rebuild with `python -I tools/combine_zwi136_laptop.py --reproject --export` from the workshop root with those science files and reference in place. The RGB16 master and three stretched layers span 3454 × 2698 pixels at 0.03962 arcsec per pixel. The common WCS projection incorporates a small rotation and translation from matching features in the published field. All three filters have full support. Median common compact-source offsets relative to F438W stay within 0.1 pixel per axis.

The ultraviolet and blue filters feed blue, F625W feeds red, and green interpolates between them with the largest contribution from F438W. Scale-dependent smoothing, per-filter asinh and tanh stretches and gentle local contrast retain faint galaxies around the trio. A continuous colour adjustment separates the UV-bright plume from redder low-surface-brightness halos. Soft highlight compression protects the bright cores. The faintest colour texture still contains noise. These are display products.

[Published comparison](https://esahubble.org/images/potw1432a/) credited to ESA/Hubble & NASA, with acknowledgement to Judy Schmidt. The reference supplies framing and comparison only.
