# DS-536 · Iapetus

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [iapetus-cassini-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.116.0/iapetus-cassini-layers.zip) (13 MB). 3 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Each supporting field has its own layers, control, masks and processing record. Includes a [616 × 616 px November 2005 full disk](auxiliary/context-cassini-4-bands.png).

The **1000 × 850 px** RGB16 master `cassini-3-bands.png` shows the boundary between the dark terrain and bright cratered ice on 31 December 2004. The GRN exposure at 173,784 km and phase 51.48° sets the scale of approximately 1.04 km per pixel. The crop turns the camera frame clockwise through 90° for comparison with PIA06167.

A separate **616 × 616 px** full-disk context view `context/cassini-4-bands.png` records 11 November 2005 at phase 62.20°, approximately 2.89 km per pixel. Its illumination and viewpoint differ. The two dates are kept separate throughout.

The master mixes GRN detail with multiband brightness. The context adds CLEAR detail. A mild power curve lifts the dark material, and smoothed channel ratios preserve the warm and cool variations. In the display only, isolated extreme responses were replaced by the corresponding single-filter local median. White pixels in `masks/display-rejection.png` mark the union of affected centres before brightness and colour smoothing, 41 in the close-up and 88 in the wider view. A few faint isolated marks and detector noise may remain. Each date has its own masks, control, layers and registration table.

## Processing and coverage

Cassini ISS narrow-angle calibrated reflectance images come from NASA's Planetary Data System Ring-Moon Systems Node. The recipe checks each input SHA-256, reads VICAR record geometry and registers the science channels by enhanced correlation with an affine transform. The output retains the native sampling of the anchor exposure. Quoted scales use nominal six-microradian pixels and distance to the body centre. Foreshortening increases towards the limb.

IR3, GRN and UV3 provide red, green and blue respectively. These enhanced colours convey spectral contrast and cannot establish composition. White filter masks indicate measured support throughout. The grayscale layers and the direct three-channel `measured-only.png` control use a common linear divisor of 0.18, with negative samples set to zero for unsigned display. There is no upper clipping in these layers or the masters. The calibrated files retain signed values.

[Published comparison](https://science.nasa.gov/resource/dark-stained-iapetus/) credited to NASA/JPL/Space Science Institute. It supplies no image values to the output.

| Input | Band | Start UTC |
|---|---|---|
| N1483152058_1_CALIB.IMG | UV3 | 2004-12-31T02:14:50.329 |
| N1483152093_1_CALIB.IMG | GRN | 2004-12-31T02:15:34.333 |
| N1483152170_1_CALIB.IMG | IR3 | 2004-12-31T02:16:47.736 |
| N1510377130_1_CALIB.IMG | CLEAR | 2005-11-11T04:43:17.443 |
| N1510377178_1_CALIB.IMG | UV3 | 2005-11-11T04:43:57.511 |
| N1510377233_1_CALIB.IMG | GRN | 2005-11-11T04:44:59.895 |
| N1510377281_1_CALIB.IMG | IR3 | 2005-11-11T04:45:43.118 |

## Reproduction

Run `python.exe -I tools/combine_week4_536_543.py 536 --export` from the workshop root after restoring the recorded source files and comparison JPEG. See `processing.json` for alignment, hashes and input metadata and `image-dimensions.csv` for completed image sizes.
