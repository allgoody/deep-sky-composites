# DS-455 · Triton

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [triton-voyager-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.115.0/triton-voyager-layers.zip) (7 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Includes a [432 × 486 px clear-filter view](auxiliary/voyager-clear.png).

The **774 × 738 px** RGB16 master `voyager-6-bands.png` uses one pixel per geometrically corrected Voyager 2 ISS narrow-angle sample on the BLUE grid. The projected sampling at body-centre distance is approximately **4.088 km per pixel**. Surface resolution varies with viewing angle and image sharpness.

The **432 × 486 px** grayscale RGB16 support `voyager-clear.png` is a separate contrast stretch of the registered clear exposure. Its crop starts at (35, 160) from the top left. All pixels in this crop are measured in CLEAR.

## Data

NASA/JPL Voyager 2 Imaging Science Subsystem via the Planetary Data System Ring-Moon Systems Node and OPUS. Processing by Mind Margins. The [Photojournal comparison](https://science.nasa.gov/photojournal/global-color-mosaic-of-triton/) is credited to NASA/JPL/USGS. It supplies no image samples to the reconstruction.

The colour channels use orange, violet and UV. Blue sets the grid. Green, blue and clear add structural detail. The 65.8° counterclockwise rotation puts the broad southern frost deposits near the bottom. The NASA comparison is a higher-resolution mosaic with a different viewing geometry. This reconstruction retains the phase and global sampling of one six-frame sequence. The 24,876 positions without a measurement in the rotated sky corners remain black. All are outside the fitted disk.

| PDS frame | Filter | UTC | Range km | Phase | km/sample | Missing on grid |
|---|---|---|---:|---:|---:|---:|
| C1138639 | ORANGE | 1989-08-25T01:01:33 | 529,844 | 38.08° | 4.155 | 130,394 |
| C1138651 | BLUE | 1989-08-25T01:11:09 | 521,349 | 38.59° | 4.088 | 25,305 |
| C1138657 | VIOLET | 1989-08-25T01:15:57 | 517,157 | 38.86° | 4.055 | 158,252 |
| C1138703 | GREEN | 1989-08-25T01:20:45 | 512,971 | 39.13° | 4.023 | 157,939 |
| C1138709 | CLEAR | 1989-08-25T01:25:33 | 508,803 | 39.40° | 3.990 | 155,766 |
| C1138715 | UV | 1989-08-25T01:30:21 | 504,709 | 39.68° | 3.958 | 47,245 |

## Method and coverage

The recipe reads signed 16-bit calibrated GEOMED samples, applies the PDS reflectance scale and accounts for the native 1000 × 1000 geometric correction grid. The original sensor measurements were already resampled by the archive. Range and phase come from OPUS. The angular scale comes from the detached PDS labels.

An approximate spherical limb fit with a nominal radius of 1353.4 km initializes registration. Matched surface features refine the rotation and offset of each exposure. Median inlier residuals span 0.70–1.10 output pixels. This is a relative alignment for display. It does not model terrain relief or provide absolute navigational geometry.

The master blends normalized measured brightness with weights tapered at the detector edges and suppresses isolated outliers. Smoothed band ratios add relative colour. A nonlinear stretch and local contrast bring out surface texture. The assigned colours are illustrative. Minor colour fringes and calibration residuals may remain. Of the full field, 205,412 positions lack at least one band. White gap masks identify missing data per filter and separate white outlier masks record rejected samples. The grayscale layers retain each registered measurement before outlier rejection with negative values floored to zero. They use per-band central median normalization followed by a common divisor of 2.55. The RGB control directly stacks the three assigned colour layers, with gaps at zero.

## Reproduction

Restore the checksummed PDS .IMG and .LBL files and their provenance ledgers under `voyager/src-images` and its supplement folder, together with `official.jpg` and `official-source.json`. From the private workshop root run

    python.exe -I tools/combine_week4_455_461_468.py 455 --export

The processing record contains input hashes, alignment parameters, colour assignments and dimensions.
