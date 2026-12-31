# DS-531 · Callisto

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [callisto-galileo-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.116.0/callisto-galileo-layers.zip) (6 MB). 3 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Includes a [728 × 728 px enhanced colour view](auxiliary/galileo-enhanced.png).

The RGB16 master `galileo-3-bands.png` and the stronger colour separation in `galileo-enhanced.png` share a **728 × 728 px** grid. Both are interpretive colour displays. Local contrast emphasizes surface features. The comparison uses the [NASA/JPL release](https://science.nasa.gov/photojournal/global-callisto-in-color/). Its pixels enter the comparison only.

## Galileo SSI observations

26 May 2001, 08:44:02–08:50:06 UTC, 739,976–743,613 km from Callisto. The 800 × 800 detector sampled about 7.52 km per pixel. Violet and 968 nm each occupy two complementary records from a single exposure. Rows 0–95 and the surviving portions from row 96 onward join without overlap. The view rotates the violet grid by 12° counterclockwise, placing north approximately 4° left of up.

The green record has missing telemetry and adjacent blocks of suspect intensity. Its zero-based row ranges 264–279, 352–367, 440–463 and 480–503 are excluded. The remaining bands carry the display across those gaps. The recipe rejects strong defective columns and infrared spikes before resampling. For weaker vertical streaks it estimates the median bias relative to the two neighbouring columns in 40-row segments. This subtraction affects only display values at the 11,477 locations identified by `masks/column-offset.png`. The layers and control retain pre-offset values.

A low-frequency interband adjustment reduces steps where coverage changes. Local median smoothing around incomplete pixels suppresses residual streaks and highlight colours soften in green gaps. Fine banding and colour uncertainty remain possible, especially across the green gaps. The 65,118 unsupported positions lie outside the disk and remain black.

## Calibration and controls

The `week4_ssi.py` helper implements the applicable phase-II steps from [USGS ISIS gllssical](https://github.com/DOI-USGS/ISIS3/blob/dev/isis/src/galileo/apps/gllssical/gllssical.cpp). The script reads the detached IMAGE record pointer, skips line prefixes and applies the matching lookup table. The byte dark frame uses the same lookup table as science DN and the conversion uses the orbit-30 group. The dark-subtracted result is multiplied by per-pixel gain, FloatToRad and the gain-state ratio, then divided by exposure in milliseconds minus the line shutter offset. Input and gain-cube gain states match. This independent reduction is intended for visual interpretation.

The script rejects DN 0 and 255, invalid gains, gains outside 0.65–1.4 times the median and calibrated samples outside (0, 5000). A robust similarity transform matches surface features to violet. Bilinear weights normalize over valid contributors. White pixels in each band mask mark retained support above 0.14 in weight. `masks/guide.png` identifies the 82,473 positions with partial band support. The displays use available measurements there. Missing signal cannot be recovered.

The 728 × 728 control `measured-only.png` maps 968 nm, green and violet into RGB. Each band also has its own registered 16-bit grayscale layer. The processing JSON lists the divisor applied to each band and records exposure metadata, warps and checksums. Missing samples stay dark in these controls. The dimensions CSV lists all exported imagery.

## Reproduction

Restore the NASA PDS REDR products, detached labels, ledgers, USGS calibration directory including selection records, and comparison JPEG and source JSON in `galileo/src-images`. From the project root run

    python.exe -I tools/combine_week4_518_531.py 531 --export

Data NASA/JPL Galileo SSI. Calibration inputs USGS ISIS. Processing by Mind Margins.
