# IC 1727 — UGC 1249

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-1727-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.46.0/ic-1727-hubble-layers.zip) (96 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

Six Hubble filters contribute to this display composite. ACS/WFC programme 12546 visit 80 supplies F606W and F814W, 900 s each, from 12 July 2012. WFC3/UVIS programme 13364 visit 47 supplies F275W (2361 s), F336W (1110 s) and F438W (956 s) from 17 August 2013. WFC3/UVIS programme 13773 visit 23 adds F657N (1545 s) from 31 July 2015. The published table lists 257 nm. The actual short-UV product here is F275W from the same visit and field as F336W and F438W. MAST URLs, sizes, observation IDs and SHA-256 digests are recorded in `hubble/src-images/provenance.json` and `supplement/provenance.json` for F275W.

Rebuild from the workshop root with `python -I tools/combine_ic1727_laptop.py --reproject --export` after restoring the reference and science files. The 3165 × 3068 RGB16 master and six stretched layers use the 0.03962 arcsec WFC3 sampling. ACS data are resampled from 0.05 arcsec. A common WCS projection with per-filter registration based on field features and compact sources brings the median offsets to within 0.03 pixel per axis against F606W. The common crop removes outer corners beyond the WFC3 footprint. The review comparison uses that same crop.

White in `masks/*-weak.png` marks 1, 45, 2 and 42 very low-weight samples in F438W, F606W, F657N and F814W respectively. These use only the same filter’s nearby weighted measurements. In reduced-coverage ACS strips, strong single-band residuals inconsistent with the other ACS filter use local medians. Two narrow F606W tracks also use interpolation across the track in F606W. White in `*-hits.png` marks these changes, including one-sample margins around the isolated hits. Some faint artefacts or lost point sources remain possible, especially in the reduced-coverage areas.

The UV and F438W dominate blue, F606W leads green, and F657N and F814W contribute most of the red. A relative F657N excess accentuates hydrogen-rich regions in pink. Weighted filtering, asinh and tanh stretches, colour smoothing and soft highlight compression preserve the diffuse bar and compact knots. The result combines epochs and is unsuitable for quantitative line or variability measurements.

[Published comparison](https://esahubble.org/images/potw1733a/) credited to ESA/Hubble & NASA. Its pixels serve only for framing and comparison.
