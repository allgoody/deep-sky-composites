# DS-443 · Hyperion

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hyperion-cassini-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.115.0/hyperion-cassini-layers.zip) (0 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [200 × 200 px clear-filter view](auxiliary/cassini-clear.png).

The **200 × 200 px** RGB16 master `cassini-4-bands.png` retains one Cassini narrow-angle image sample per output pixel.

The 23 February 2006 images run from 18:20:19 to 18:22:37 UTC at approximately 581,600 km, or 3.49 km per pixel. The illuminated body spans about 94 pixels. The frame keeps that sampling. The comparison is the published movie poster reduced to match. The exact poster exposure IDs are uncertain. The **200 × 200 px** `cassini-clear.png` support isolates the relief without the colour map.

## Processing

The script reads calibrated I/F data from the NASA Planetary Data System Ring-Moon Systems Node. It checks each SHA256 digest, derives the 8192-byte image offset from the internal VICAR record geometry and subtracts each sky median. Enhanced correlation aligns each filter to the clear image by translation. A smoothed ultraviolet to infrared ratio weighted by green maps subtle colour differences. Contrast-enhanced clear light gives the master its brightness and structure. The false colours are interpretive and cannot establish surface composition.

The four individual layers and measured control use a shared 3.3× linear display scale after sky subtraction. White masks indicate supported samples. The control shows registered UV3, GRN and IR3 channels prior to the artistic colour mapping. The [NASA reference](https://science.nasa.gov/resource/multicolor-hyperion/) provides comparison pixels only. Credit NASA/JPL/Space Science Institute. Processing by Mind Margins.

## Reproduction

Restore the source IMG and LBL files, provenance and checksum ledgers, comparison JPEG and source JSON in `cassini/src-images`. From the project root run

    python.exe -I tools/combine_week4_443_448.py 443 --export

The processing JSON records OPUS metadata and transforms. The dimensions CSV lists all exported sizes.