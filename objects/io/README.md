# DS-507 · Io

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [io-galileo-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.115.0/io-galileo-layers.zip) (10 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [792 × 770 px natural-colour interpretation](auxiliary/galileo-natural.png).

The **792 × 770 px** RGB16 master `galileo-4-bands.png` emphasizes volcanic colour differences. The **792 × 770 px** supporting `galileo-natural.png` uses warmer and softer colour. Neither is a photometric colour standard.

## Observations

Galileo SSI sequence G2ISSRFMON01, 7 September 1996, approximately 486,800 km from Io. Green provides 800 × 800 samples at about 4.94 km per pixel. Violet, red and 756 nm use summation mode. Their measured 400 × 400 arrays occupy the upper left of padded 800 × 800 records. Jupiter's clouds form the measured background. The image begins at (4, 1) on the green grid with north approximately 3.35° right of up. Io extends to the upper and right edges of the available view.

## Calibration and colour

The local `week4_ssi.py` helper implements the applicable phase-II steps from [USGS ISIS gllssical](https://github.com/DOI-USGS/ISIS3/blob/dev/isis/src/galileo/apps/gllssical/gllssical.cpp). The script uses the detached IMAGE record pointer and skips the 200-byte prefix on each line. It reads tiled USGS calibration cubes and the selected full or summed lookup table. Signed dark current is divided by PicScale 300 and subtracted from the weighted DN. The result is multiplied by the per-sample gain, the default FloatToRad coefficient and the gain-state ratio, then divided by exposure in milliseconds minus the per-line shutter offset. Input and gain-cube gain states agree. Selection records name the specific dark, gain and shutter products. These are independent display reductions without absolute radiometric validation.

The recipe rejects DN 0 and 255, invalid gains, outlying gains beyond 0.65–1.4 times the median and nonphysical or extreme calibrated samples. The green frame contains 238 saturated samples, red 4316. The code resamples summed measurements and aligns surface structure to the green frame by an affine fit. Per-band masks mark fully supported samples in white. A separate guide mask marks the 30,882 output locations with incomplete band support. The display uses scaled companion bands there. The same mask also marks output column 461, where a detector streak crosses Io and Jupiter. The display replaces the affected green column with the mean of its immediate green neighbours plus the local 756 nm residual scaled by 1.34. The original measurements remain in the green layer and control. Every displayed position has measured support. Saturated detail and telemetry losses cannot be recovered.

The violet and green images supply the short and middle wavelengths, with the longer-wave signal weighted toward 756 nm and 17% red. Both views use high-frequency green detail. The control retains separate violet, green and 756 nm intensities with unsupported samples dark. The [NASA/JPL reference](https://science.nasa.gov/photojournal/global-view-of-io-natural-and-falseenhanced-color/) uses three bands. No published pixels enter the displays.

## Reproduction

Restore NASA PDS REDR files and labels, both ledgers, the full calibration folder with selection records, and the comparison JPEG and its source JSON under `galileo/src-images`. From the project root run

    python.exe -I tools/combine_week4_507.py 507 --export

The processing JSON records exposure metadata, calibration coefficients and registration transforms. The dimensions CSV lists the exported files. Data NASA/JPL Galileo SSI, calibration inputs USGS ISIS. Processing by Mind Margins.