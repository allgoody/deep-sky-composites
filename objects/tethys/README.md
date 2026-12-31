# DS-430 · Tethys

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [tethys-cassini-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.114.0/tethys-cassini-layers.zip) (6 MB). 6 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Separate measured-only controls are included for 2005 and 2006. Includes a [548 × 548 px 2006 colour view](auxiliary/cassini-2006.png).

The **873 × 846 px** RGB16 master `cassini-3-bands.png` retains one Cassini ISS narrow-angle sample per output pixel.

The 11 September 2005 **873 × 846 px** scene includes the rings of Saturn. BL1, GRN and RED observations from 08:21:08–08:22:00 UTC record an approximately 90-pixel Tethys at 1,982,688–1,982,732 km, phase 82.58–82.60° and 11.88 km per pixel. The archive labels say SKY. The OPUS encounter geometry, illuminated disk, ring separation, filters and timing match the NASA view closely. The release provides no unique image identifiers, so the exact match remains inferred.

The separate **548 × 548 px** `cassini-2006.png` support uses the 31 December 2006 observation from 20:38:36–20:42:16 UTC at 413,701–415,287 km and 9.71–9.74° phase. It samples about 2.48 km per pixel and shows a different aspect with a much larger illuminated fraction. Its source labels explicitly name Tethys. The two epochs share no image samples. The 2006 control, masks and layers carry separate year labels.

The recipe rotates the 2005 scene counterclockwise by 90°, aligns the moon and rings separately to GRN and transitions between these transforms in empty sky. The 2006 view uses affine alignment to GRN. Both use a colour-balanced RGB stretch and local contrast enhancement. These are display colours.

## Data and verification

Cassini ISS calibrated I/F images and PDS labels come from the PDS Ring-Moon Systems Node. The recipe checks SHA256 digests and derives the image offset of 8192 bytes from the internal VICAR record geometry. It subtracts a per-frame sky median, then checks the registered footprint for full coverage. White masks indicate supported samples. The controls show registered colour channels before the artistic stretch. The [NASA comparison](https://science.nasa.gov/resource/hue-and-contrast/) contributes no pixels.

## Reproduction

Restore the source IMG and LBL files, provenance and checksum ledgers for both the main and alternative directories, the comparison JPEG and its source JSON under `cassini/src-images`. From the project root run

    python.exe -I tools/combine_week4_424_430_437.py 430 --export

The processing JSON records OPUS metadata and registration transforms. The dimensions CSV lists all exported sizes. Credit NASA/JPL/Space Science Institute. Processing by Mind Margins.
