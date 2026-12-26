# N159 – the western field

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [n159-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.48.0/n159-hubble-layers.zip) (14 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes an unrepaired JPEG and 2752 x 3243 px context image with unsupported regions black. The wide mask marks those regions in white.

The 1400 × 1400 RGB16 master covers 70 × 70 arcsec in the Large Magellanic Cloud at 0.05 arcsec per pixel. The crop keeps the orientation of [ESA/Hubble image potw2547a](https://esahubble.org/images/potw2547a/) and shows the bright southern gas and dust arcs. Reference credit ESA/Hubble & NASA, R. Indebetouw.

Hubble programme 13292 supplies five calibrated DRCs. ACS/WFC visits 08 and A8 on 20 April 2014 provide F555W (1204 and 1186 s) and F814W (1280 and 1281 s). WFC3/UVIS visit 07 on 12 October 2014 supplies F656N (2784 s). The two ACS visits were combined per band after weighting, background matching and subpixel alignment. The differential phase shifts measured between visits were about 0.1 pixel horizontally and 0.4 vertically. H-alpha was resampled to the ACS scale. The published image provided framing and alignment checks only.

The crop uses columns 450–1849 and rows 1630–3029 of the 2752 × 3243 projected field, zero-based. All three bands have measured support throughout. The two ACS pointings share a diagonal detector gap. The wide review JPEG leaves unsupported areas black and the wide mask marks them white. The locator on the full reference shows the master boundary.

Display layers use weighted smoothing, nonlinear stretching and local contrast. F555W is cool blue-cyan, F656N red-pink and F814W warm red. The continuum colour contrast is stronger on point sources. Bright gas has reduced red saturation to keep its dust texture legible. In both ACS visits two stars near the lower centre leave charge trails. Separate white bleed masks show cosmetic estimates from the same band 9–10 rows away. Their positions are also visible in the narrowband exposure. The unrepaired JPEG preserves the ACS trails. These display values are unsuitable for photometry.

Restore the five MAST files using `inputs-sha256.json` and `provenance.json` in `hubble/src-images/` and its `supplement/` directory, plus the reference JPEG. Run `python -I tools/combine_n159_laptop.py --reproject --export` from the workshop. The master, layers, masks and comparisons are in `hubble/out/`.
