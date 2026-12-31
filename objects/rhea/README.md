# DS-448 · Rhea

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [rhea-cassini-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.115.0/rhea-cassini-layers.zip) (6 MB). 6 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Includes a [620 × 600 px natural-colour interpretation](auxiliary/cassini-natural.png).

The **620 × 600 px** RGB16 master `cassini-6-bands.png` retains one Cassini narrow-angle image sample per output pixel.

The 17 January 2007 sequence runs from 13:48:35 to 13:53:36 UTC at 596,843–598,799 km, or about 3.58 km per pixel on the clear frame. The **620 × 600 px** `cassini-natural.png` support combines BL1, GRN and RED chromatic differences with the clear-filter relief. This is a natural-looking interpretation. The NASA comparison uses the right panel for the master and the left panel for the supporting view.

## Processing

The script reads calibrated I/F data from the NASA Planetary Data System Ring-Moon Systems Node. It checks each SHA256 digest, derives the 8192-byte image offset from the internal VICAR record geometry and subtracts each sky median. Enhanced correlation aligns each filter to the clear image by affine transformation. A smoothed ultraviolet to infrared ratio weighted by green maps subtle colour differences. Contrast-enhanced clear light gives the master its brightness and structure. The false colours are interpretive and cannot establish surface composition.

White masks indicate supported samples. The control shows registered UV3, GRN and IR3 channels prior to the artistic colour mapping. The [NASA reference](https://science.nasa.gov/resource/color-across-rhea/) provides comparison pixels only. Credit NASA/JPL/Space Science Institute. Processing by Mind Margins.

## Reproduction

Restore the source IMG and LBL files, provenance and checksum ledgers, comparison JPEG and source JSON in `cassini/src-images`. From the project root run

    python.exe -I tools/combine_week4_443_448.py 448 --export

The processing JSON records OPUS metadata and transforms. The dimensions CSV lists all exported sizes.