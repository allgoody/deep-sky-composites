# DS-518 · Ganymede

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ganymede-galileo-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.116.0/ganymede-galileo-layers.zip) (9 MB). 4 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [800 × 800 px enhanced colour view](auxiliary/galileo-enhanced.png).

The RGB16 master `galileo-4-bands.png` and the stronger colour separation in `galileo-enhanced.png` share a **800 × 800 px** grid. Both are interpretive colour displays. Local contrast emphasizes surface features. The comparison uses the [NASA/JPL release](https://science.nasa.gov/photojournal/ganymede-color-global/). Its pixels enter the comparison only.

## Galileo SSI observations

26 June 1996, 08:45:09–08:47:05 UTC, 665,171–666,368 km from Ganymede. Red provides the finer detail at approximately 6.75 km per pixel on an 800 × 800 detector. The three summed exposures in violet, green and 756 nm sample about 13.5 km per pixel in the upper-left 400 × 400 pixels of each padded record. After matching surface landmarks, the view rotates the violet grid by 180° and places north approximately 14° right of up.

The high-resolution red record begins at row 128, which limits detail at the south pole. Six saturated red samples are excluded. The higher weight on red increases definition wherever red is available. The bright transition near the eastern limb is visible in all four measurements, shown separately in `check.jpg` in red, violet, infrared and green order. The dim western limb reaches the edge of available data. The 10,500 locations without measurements fall within 20 pixels of a frame edge. They remain black.

## Calibration and controls

The `week4_ssi.py` helper implements the applicable phase-II steps from [USGS ISIS gllssical](https://github.com/DOI-USGS/ISIS3/blob/dev/isis/src/galileo/apps/gllssical/gllssical.cpp). The script reads the detached IMAGE record pointer, skips line prefixes and applies the matching lookup table. The signed dark frame uses PicScale 300 and the conversion uses the default orbit group. The dark-subtracted result is multiplied by per-pixel gain, FloatToRad and the gain-state ratio, then divided by exposure in milliseconds minus the line shutter offset. Input and gain-cube gain states match. This independent reduction is intended for visual interpretation.

The script rejects DN 0 and 255, invalid gains, gains outside 0.65–1.4 times the median and calibrated samples outside (0, 5000). A robust similarity transform matches surface features to violet. Bilinear weights normalize over valid contributors. White pixels in each band mask mark retained support above 0.14 in weight. `masks/guide.png` identifies the 113,860 positions with partial band support. The displays use available measurements there. Missing signal cannot be recovered.

The 800 × 800 control `measured-only.png` maps 756 nm, green and violet into RGB. Each band also has its own registered 16-bit grayscale layer. The processing JSON lists the divisor applied to each band and records exposure metadata, warps and checksums. Missing samples stay dark in these controls. The dimensions CSV lists all exported imagery.

## Reproduction

Restore the NASA PDS REDR products, detached labels, ledgers, USGS calibration directory including selection records, and comparison JPEG and source JSON in `galileo/src-images`. From the project root run

    python.exe -I tools/combine_week4_518_531.py 518 --export

Data NASA/JPL Galileo SSI. Calibration inputs USGS ISIS. Processing by Mind Margins.
