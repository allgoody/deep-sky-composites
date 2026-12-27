# N44 superbubble

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [n44-superbubble-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/n44-superbubble-hubble-layers.zip) (162 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The 3,620 × 2,660 px RGB16 overview spans the central cavity and its surrounding ridges in the Large Magellanic Cloud. A separate 3,400 × 4,250 px RGB16 image resolves the pillars on the lower right of the frame at native sampling. The locator outlines the wide view in yellow and the rim detail in green. [Hubble release potm2608a](https://esahubble.org/images/potm2608a/) provided framing and colour guidance only. Reference credit goes to ESA/Hubble & NASA, D. Gouliermis.

## Observations and processing

Hubble programme 14689 observed this region with WFC3/UVIS on 2–15 October 2017. F555W contributes blue and F814W red, with an intermediate green channel based on both. Both calibrated skycell mosaics (p0115x15y03) were projected onto the same tangent plane. Across 40 patches the median F814W displacement relative to F555W was approximately 0.01 px right and 0.015 px down. No additional shift was needed.

The wide view takes a support-weighted mean over 3 × 3 subpixels, yielding approximately 0.12 arcsec per pixel. The rim uses approximately 0.04 arcsec per pixel. Both use a band-dependent background floor, asinh stretch and local contrast. Broad colour differences track the measured band ratio. Peak compression limits the brightness of stars over the fainter gas. The two monochrome layers retain the individual stretches before display correction.

## Coverage and artefacts

The wide field lacks F555W at 134 positions and F814W at 50. Where only one band is missing the primary uses nearby samples of the same band. At 43 saturated positions lacking both bands it displays flat near-white values. The control image shows all 141 positions in black and leaves a pair of likely instrumental reflections untouched.

In the primary we reduced those two elliptical reflections by fitting a robust local plane around them and subtracting a tapered, capped positive residual within the ellipses. Some reflected light can remain and low-contrast structures inside the ellipses are uncertain. The reflection diagnostic shows the original on the left and the corrected display on the right. The reflection mask marks all 79,062 output positions changed by the correction, including the small effect of local contrast beyond the two arcs. No other changes separate the primary from its control.

The separate rim view has no reflection correction. Its mask marks the union of the 649 unavailable F555W samples and 194 unavailable F814W samples, totalling 654 positions. Of these, 189 are missing in both filters and marked near white as above. The images are for visual review. Use calibrated inputs for photometry.

## Reproduction

The source ledger covers 410 retained byte ranges from the two MAST skycell mosaics, including headers and selected SCI and WHT rows. Restore the exact paths in hubble/src-images/provenance.json using each recorded archive URL and half-open interval [l, r). HTTP Range requests end at r − 1. Verify the byte count and SHA-256 of every excerpt against the ledger. These are range-level hashes only. Preserve the reference JPEG separately for the comparison and locator. From the workshop root use the isolated environment to run `python -I tools/combine_week2_154_178.py --n44 --stage --export`.

