# DS-461 · Miranda

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [miranda-voyager-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.115.0/miranda-voyager-layers.zip) (3 MB). 4 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Includes a [362 × 476 px clear-filter view](auxiliary/voyager-clear.png).

The **434 × 476 px** RGB16 master `voyager-4-bands.png` uses one pixel per geometrically corrected Voyager 2 ISS narrow-angle sample on the GREEN grid. The projected sampling at body-centre distance is approximately **1.123 km per pixel**. Surface resolution varies with viewing angle and image sharpness.

The **362 × 476 px** grayscale RGB16 support `voyager-clear.png` is a separate contrast stretch of the registered clear exposure. Its crop starts at (72, 0) from the top left. All pixels in this crop are measured in CLEAR.

## Data

NASA/JPL Voyager 2 Imaging Science Subsystem via the Planetary Data System Ring-Moon Systems Node and OPUS. Processing by Mind Margins. The [Photojournal comparison](https://science.nasa.gov/photojournal/miranda-highest-resolution-color-picture/) is credited to NASA/JPL. It supplies no image samples to the reconstruction.

Green, violet and UV supply colour. Clear contributes to brightness. The green image preserves the illuminated left limb beyond the clear frame and the left edge of the published crop. The UV frame is softer, with fewer common landmarks. The full disk fits in the available field.

| PDS frame | Filter | UTC | Range km | Phase | km/sample | Missing on grid |
|---|---|---|---:|---:|---:|---:|
| C2684409 | CLEAR | 1986-01-24T15:01:33 | 146,885 | 16.47° | 1.152 | 30,627 |
| C2684411 | VIOLET | 1986-01-24T15:03:09 | 145,044 | 16.32° | 1.137 | 18,766 |
| C2684413 | GREEN | 1986-01-24T15:04:45 | 143,203 | 16.16° | 1.123 | 0 |
| C2684415 | UV | 1986-01-24T15:06:21 | 141,482 | 16.02° | 1.109 | 11,375 |

## Method and coverage

The recipe reads signed 16-bit calibrated GEOMED samples, applies the PDS reflectance scale and accounts for the native 1000 × 1000 geometric correction grid. The original sensor measurements were already resampled by the archive. Range and phase come from OPUS. The angular scale comes from the detached PDS labels.

An approximate spherical limb fit with a nominal radius of 235.8 km initializes registration. Matched surface features refine the rotation and offset of each exposure. Median inlier residuals span 0.68–1.20 output pixels. This is a relative alignment for display. It does not model terrain relief or provide absolute navigational geometry.

The master blends normalized measured brightness with weights tapered at the detector edges and suppresses isolated outliers. Smoothed band ratios add relative colour. A nonlinear stretch and local contrast bring out surface texture. The assigned colours are illustrative. Minor colour fringes and calibration residuals may remain. Of the full field, 30,627 positions lack at least one band. White gap masks identify missing data per filter and separate white outlier masks record rejected samples. The grayscale layers retain each registered measurement before outlier rejection with negative values floored to zero. They use per-band central median normalization followed by a common divisor of 2.55. The RGB control directly stacks the three assigned colour layers, with gaps at zero.

## Reproduction

Restore the checksummed PDS .IMG and .LBL files and their provenance ledgers under `voyager/src-images`, together with `official.jpg` and `official-source.json`. From the private workshop root run

    python.exe -I tools/combine_week4_455_461_468.py 461 --export

The processing record contains input hashes, alignment parameters, colour assignments and dimensions.
