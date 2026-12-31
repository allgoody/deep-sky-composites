# DS-424 · Mimas

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [mimas-cassini-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.114.0/mimas-cassini-layers.zip) (4 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [597 × 625 px clear-filter view](auxiliary/cassini-clear.png).

The **597 × 625 px** RGB16 master `cassini-4-bands.png` retains one Cassini ISS narrow-angle sample per output pixel.

The 20 November 2006 sequence runs from 23:09:54 to 23:23:23 UTC at 147,699–149,449 km. The published nominal sampling is 0.898 km per pixel. The 13-minute separation introduces some residual relief mismatch near the terminator. Colour is smoothed over a 12-pixel Gaussian scale.

The **597 × 625 px** `cassini-clear.png` support shows the relief in monochrome. The recipe rotates the view clockwise by 90° and aligns each band to the clear-filter exposure with an affine transform. A smoothed UV3 to IR3 ratio weighted by GRN supplies regional colour. Contrast-enhanced clear light supplies brightness. The false-colour palette is an independent interpretation. It does not measure local composition.

## Data and verification

Cassini ISS calibrated I/F images and PDS labels come from the PDS Ring-Moon Systems Node. The recipe checks SHA256 digests and derives the image offset of 8192 bytes from the internal VICAR record geometry. It subtracts a per-frame sky median, then checks the registered footprint for full coverage. White masks indicate supported samples. The controls show registered colour channels before the artistic stretch. The [NASA comparison](https://science.nasa.gov/photojournal/multicolor-mimas/) contributes no pixels.

## Reproduction

Restore the source IMG and LBL files, provenance and checksum ledgers, the comparison JPEG and its source JSON under `cassini/src-images`. From the project root run

    python.exe -I tools/combine_week4_424_430_437.py 424 --export

The processing JSON records OPUS metadata and registration transforms. The dimensions CSV lists all exported sizes. Credit NASA/JPL/Space Science Institute. Processing by Mind Margins.
