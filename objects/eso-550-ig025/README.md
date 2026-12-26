# ESO 550-IG025 · DS-274

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [eso-550-ig025-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.50.0/eso-550-ig025-hubble-layers.zip) (10 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The RGB16 master and two stretched 16-bit grayscale layers measure **2,124 × 2,124 px**, at 0.05 arcsec per pixel. The preview measures 1,900 × 1,900 px and the central detail measures 930 × 640 px.

## Source and registration

Hubble ACS/WFC programme 10592, visit 13 on 31 August 2006. Calibrated drizzled products from MAST provide F435W (1260 s) and F814W (720 s). Source records and SHA-256 digests identify both FITS products.

The recipe rotates both science planes onto the same sky grid using the FITS WCS and normalizes interpolation by valid coverage. Measured median offsets (F435W minus F814W) were (+0.01, +0.20) px across 102 pairs of bright local maxima matched within two pixels. The WCS solution is retained. The field is centred on the published sky coordinates with minor framing differences.

## Image treatment

A stepped sky estimate reduces the detector background discontinuity. Positive and negative outliers are replaced from local same-band medians using coverage, surrounding structure and the other filter as checks. A signal-dependent blur suppresses sky noise. The asinh stretches use F435W for blue and F814W for red, with a synthesized green channel from both bands. Mild local contrast and colour adjustments reveal dust and faint tidal structures. Fine particle hits and small background differences can remain at the detector join. Use the original calibrated data for photometry.

Both filters provide coverage throughout the displayed field. White coverage pixels indicate support. White outlier pixels mark median replacements.

## Reproduction and credits

Restore the two FITS files and the reference JPEG to hubble/src-images/. Run the workshop Python in isolated mode with hubble/out/combine_eso550ig025.py --prep --force --export.

[ESA/Hubble comparison image](https://esahubble.org/images/heic0810ck/) by NASA, ESA, the Hubble Heritage Team (STScI/AURA)-ESA/Hubble Collaboration and A. Evans (University of Virginia, Charlottesville/NRAO/Stony Brook University). The published image is used only for comparison.

