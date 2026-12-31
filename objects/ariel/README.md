# DS-468 · Ariel

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ariel-voyager-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.115.0/ariel-voyager-layers.zip) (7 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Includes a [848 × 612 px clear-filter view](auxiliary/voyager-clear.png).

The **936 × 646 px** RGB16 master `voyager-4-bands.png` uses one pixel per geometrically corrected Voyager 2 ISS narrow-angle sample on the GREEN grid. The projected sampling at body-centre distance is approximately **1.288 km per pixel**. Surface resolution varies with viewing angle and image sharpness.

The **848 × 612 px** grayscale RGB16 support `voyager-clear.png` is a separate contrast stretch of the registered clear exposure. Its crop starts at (60, 0) from the top left. All pixels in this crop are measured in CLEAR.

## Data

NASA/JPL Voyager 2 Imaging Science Subsystem via the Planetary Data System Ring-Moon Systems Node and OPUS. Processing by Mind Margins. The [Photojournal comparison](https://science.nasa.gov/photojournal/ariel-highest-resolution-color-picture/) is credited to NASA/JPL. It supplies no image samples to the reconstruction.

Green, violet and UV supply colour. Clear contributes to brightness. The NASA comparison description names green, blue and violet. No blue exposure was present in the selected sequence, so UV was assigned to blue and violet to green. The partial hemisphere retains the observed terminator. The crop excludes the unexposed upper strips of the detector. There is no reconstruction of terrain outside the photographed limb.

| PDS frame | Filter | UTC | Range km | Phase | km/sample | Missing on grid |
|---|---|---|---:|---:|---:|---:|
| C2684338 | CLEAR | 1986-01-24T14:36:45 | 166,302 | 31.53° | 1.304 | 13,609 |
| C2684340 | VIOLET | 1986-01-24T14:38:21 | 165,258 | 31.98° | 1.296 | 85,733 |
| C2684342 | GREEN | 1986-01-24T14:39:57 | 164,212 | 32.44° | 1.288 | 41,147 |
| C2684344 | UV | 1986-01-24T14:41:33 | 163,238 | 32.87° | 1.280 | 109,103 |

## Method and coverage

The recipe reads signed 16-bit calibrated GEOMED samples, applies the PDS reflectance scale and accounts for the native 1000 × 1000 geometric correction grid. The original sensor measurements were already resampled by the archive. Range and phase come from OPUS. The angular scale comes from the detached PDS labels.

An approximate spherical limb fit with a nominal radius of 578.9 km initializes registration. Matched surface features refine the rotation and offset of each exposure. Median inlier residuals span 0.71–1.31 output pixels. This is a relative alignment for display. It does not model terrain relief or provide absolute navigational geometry.

The master blends normalized measured brightness with weights tapered at the detector edges and suppresses isolated outliers. Smoothed band ratios add relative colour. A nonlinear stretch and local contrast bring out surface texture. The assigned colours are illustrative. Minor colour fringes and calibration residuals may remain. Of the full field, 150,250 positions lack at least one band. White gap masks identify missing data per filter and separate white outlier masks record rejected samples. The grayscale layers retain each registered measurement before outlier rejection with negative values floored to zero. They use per-band central median normalization followed by a common divisor of 3.10204. The RGB control directly stacks the three assigned colour layers, with gaps at zero.

## Reproduction

Restore the checksummed PDS .IMG and .LBL files and their provenance ledgers under `voyager/src-images`, together with `official.jpg` and `official-source.json`. From the private workshop root run

    python.exe -I tools/combine_week4_455_461_468.py 468 --export

The processing record contains input hashes, alignment parameters, colour assignments and dimensions.
