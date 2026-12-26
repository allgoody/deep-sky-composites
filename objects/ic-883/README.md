# IC 883 (Arp 193) · DS-271

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ic-883-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.50.0/ic-883-hubble-layers.zip) (67 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up and a measured-only control.

The RGB16 master and two stretched 16-bit grayscale layers measure **3,296 × 3,296 px**, at 0.05 arcsec per pixel. The preview measures 1,900 × 1,900 px and the central detail measures 970 × 940 px.

## Source and registration

Hubble ACS/WFC programme 10592, visit 47 on 11 January 2006. Calibrated drizzled products from MAST provide F435W (1290 s) and F814W (740 s). Source records and SHA-256 digests identify both FITS products.

The recipe rotates both science planes onto the same sky grid using the FITS WCS and normalizes interpolation by valid coverage. Measured median offsets (F435W minus F814W) were (+0.01, +0.06) px across 298 pairs of bright local maxima matched within two pixels. The WCS solution is retained. The field is centred on the published sky coordinates with minor framing differences.

## Image treatment

A stepped sky estimate reduces the detector background discontinuity. Positive and negative outliers are replaced from local same-band medians using coverage, surrounding structure and the other filter as checks. A signal-dependent blur suppresses sky noise. The asinh stretches use F435W for blue and F814W for red, with a synthesized green channel from both bands. Mild local contrast and colour adjustments reveal dust and faint tidal structures. Fine particle hits and small background differences can remain at the detector join. Use the original calibrated data for photometry.

All F435W pixels have support. In F814W, 31 locations in a narrow column near the right margin have no weight. They are black in the grayscale F814W layer and the measured-only RGB alternative. The display master uses weighted same-band neighbourhood estimates at these locations. White coverage pixels indicate support. White outlier pixels mark median replacements.

## Reproduction and credits

Restore the two FITS files and the reference JPEG to hubble/src-images/. Run the workshop Python in isolated mode with hubble/out/combine_ic883.py --prep --force --export.

[ESA/Hubble comparison image](https://esahubble.org/images/heic0810au/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The published image is used only for comparison.

