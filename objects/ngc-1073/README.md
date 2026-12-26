# NGC 1073

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1073-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.34.0/ngc-1073-hubble-layers.zip) (39 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP also includes one mask per filter. See the processing notes for the mask values.

## Observations

Hubble ACS/WFC programme 10001, visit 02, observed the barred spiral on 18 November 2003. The two drizzled MAST products provide 2,160 s in F435W and 2,240 s in F606W. See `inputs-sha256.json` for their filenames and SHA-256 checksums.

## Display

The 3,840 × 3,064 RGB16 view retains 0.05 arcsec pixels. Header astrometry and a small global translation and roll from the reference stars and knots reproduce the published field, with 52 columns trimmed at left to exclude an unobserved wedge and one row removed in height.

F435W supplies blue and F606W red, with an intermediate green channel. The rendering uses a sky offset per band, a nonlinear stretch, smoothing in faint regions, local contrast and a warmer balance in the luminous bar. Each grayscale layer has its own display stretch. The two coverage masks show positive projected weight in white. F435W is complete. Two tiny gaps in F606W (six and four pixels) are black in its mask and interpolated from neighbouring F606W samples only. Isolated spikes lacking support in the second filter were suppressed within their own bands. The lower-weight strip along the detector boundary can show increased noise. Use the FITS files for photometry.

Private workflow runs `tools/combine_122123_laptop.py 122 --project --export`.

## Reference

[ESA/Hubble heic1202a](https://esahubble.org/images/heic1202a/) by NASA & ESA. The published image provided framing and a visual comparison only.
