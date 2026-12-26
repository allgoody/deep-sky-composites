# NGC 2903 – a galactic bar in two Hubble filters

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-2903-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.52.0/ngc-2903-hubble-layers.zip) (63 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes masks and a full-size unrepaired control.

This 3825 × 1929 RGB16 view uses the two public ACS/WFC mosaics from Hubble programme 9788, visit 15 on 1 March 2004. F658N (700 s) supplies short-wavelength detail and violet highlights in emission regions. F814W (120 s) supplies much of the warm starlight and dust-lane structure. These are display colours. Emission in F658N can include H-alpha and [N II].

The optical pair follows [ESA/Hubble potw1917a](https://esahubble.org/images/potw1917a/). Credit ESA/Hubble & NASA, L. Ho et al. The comparison image was used for framing and registration only. The inventory points to two WFC3 fields from programme 15654. Each covers only part of this release field. The ACS visit matches its two named filters and reaches both ends of the bar in a single pointing.

Each band uses a weight-aware projection at approximately 0.05 arcsec per pixel. A similarity fit to matching features gave median residuals of 0.13 and 0.14 pixels over 210 patches. Trimming 60 pixels from each side and 14 from the top and bottom of the reference grid excludes unsupported margins.

F814W is a single exposure with visible particle tracks, hot pixels and deep negative outliers. A local median test, with narrowband structure used to help distinguish real sources, flags strong outliers. The white repair mask covers approximately 1.23% of the field including a one-pixel border. The master uses a three-pixel inpainting radius with F814W neighbours only. Some compact sources may be affected and residual tracks may remain. Compare `unrepaired.png` before interpreting fine detail. The layers include display stretches. Local contrast and highlight compression bring out dust and knots. The result is unsuitable for quantitative measurements.

Restore the two FITS files to `hubble/src-images/` using the URLs and SHA-256 values in `provenance.json`. The comparison uses `official.jpg`. Run `python -I tools/combine_ngc2903_laptop.py --reproject --export` from the workshop. The master, registered layers, mask and comparison files are in `hubble/out/`.
