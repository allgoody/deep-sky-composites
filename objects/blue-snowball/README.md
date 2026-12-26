# Blue Snowball — NGC 7662

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [blue-snowball-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.45.0/blue-snowball-hubble-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Hubble WFPC2/PC1 programme 6943, visit 08, 8 June 1997. F631N (300 s, [O I]) drives blue, F656N (100 s, Hα) drives green and F658N (400 s, [N II]) drives red. All three are physically red optical lines. This is a representative-colour image. The three drizzled MAST products and their observation IDs, lengths, links and SHA-256 are in `hubble/src-images/provenance.json`.

Rebuild from the lab root with `python -I tools/combine_bluesnowball_laptop.py --reproject --export` with the science inputs and reference present. The 725 × 717 RGB16 master and three stretched layers use a common WCS projection with 0.04554 arcsec sampling. The central star peaks in the same smoothed pixel in all three images. A clockwise 13.55° turn from the published orientation aligns the field with the detector, keeping the outer knots and avoiding unsupported corner wedges. North lies about 120° clockwise from up. The review reference is rotated around the central star and trimmed to match. Black wedges in that comparison alone mark areas beyond the reference.

The PC1 data contain many isolated hits, narrow defects and a few very weak samples. In `masks/`, white in each `*-support.png` marks low or absent weight (15, 12 and 14 samples in wavelength order). White in `*-hits.png` marks suspect positive outliers and a one-sample margin (16,877, 6,687 and 30,913 samples). The central eight-pixel radius is protected from hit rejection. Normalised smoothing uses nearby measurements from the same band only. Rejected samples lie within four pixels of valid data. This can soften tiny knots and some residual grain remains.

Individual asinh and tanh stretches control dynamic range. Relative filter strengths and local Hα contrast separate the red outer filaments from the green shell and violet inner ring. Compact peaks common to all channels are desaturated toward white. Photometric measurements require the calibrated inputs.

[Published comparison](https://esahubble.org/images/opo9738c20/) credited to Bruce Balick, Jason Alexander, Arsen Hajian, Yervant Terzian, Mario Perinotto, Patrizio Patriarchi and NASA / ESA. The published image is used only for comparison and framing.
