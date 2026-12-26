# Hubble Deep Field South · WFPC2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [hubble-deep-field-south-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.55.0/hubble-deep-field-south-hubble-layers.zip) (80 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The stepped black corner follows the original Hubble WFPC2 footprint. The Planetary Camera chip covers a smaller patch of sky than each wide-field chip. The shape here follows the published framing and removes the noisy outer edges of the mosaics. Black outside the footprints represents omitted or unavailable coverage.

The RGB16 master, its four grayscale layers and four white-for-coverage masks and the strict measured-only control measure 3,736 × 3,736 px. The 1,800 × 1,800 px preview is reduced. The detail is a 920 × 920 px native crop. The display scale is 0.03986 arcsec per pixel, matching the drizzled archive mosaics. North points 5.7° right of vertical.

## Inputs and processing

The [STScI HDF-S WFPC2 Version 2 archive](https://archive.stsci.edu/pub/hdf_south/version2/wfpc2_version2/) supplies four calibrated stacks and their independent weight maps. The archive documents its [background, alignment and detector corrections](https://archive.stsci.edu/pub/hdf_south/version2/wfpc2_version2/readme_wfpc2_version2.txt). The separate recovery ledger includes exact source links, file sizes and locally computed SHA-256 digests. The files are retained because there is no independent published cryptographic checksum in that directory.

- F300W and F450W contribute ultraviolet and blue signal to the display blue channel.
- F606W plus a little F450W supplies green. F814W supplies red.
- The common projection uses the FITS sky coordinates and a framing offset checked against the publication. Subpixel band corrections use the measured F606W field as the anchor. Patch correlations show residuals below 0.71 px in the two optical and near-IR checks and up to 1.03 px for weak ultraviolet sources.
- A clipped local background estimate, weight-dependent smoothing, nonlinear stretch and mild local contrast preserve bright source separation. Faint colours and noise vary across chip joins. The layers are for inspection and the display is unsuitable for quantitative measurements.

All four bands have reliable weight at 11,166,382 of 11,179,291 positions within the stepped frame (99.885%). The display suppresses low-weight edges and uses nearby same-band smoothing at small internal gaps. The control blacks out all positions lacking support in any one band. No reference pixels were used to fill the missing corner.

## Reference and reproduction

[ESA/Hubble opo9841e](https://esahubble.org/images/opo9841e/) · R. Williams (STScI), the HDF-S Team, and NASA / ESA. The published image is for framing and comparison only.

Run `..\.venv-composites\Scripts\python.exe -I tools/combine_week2_deepfield.py --check --export` from the lab root with the archived science and weight images in place.

