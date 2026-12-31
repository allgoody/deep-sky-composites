# DS-543 · Enceladus

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [enceladus-cassini-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.116.0/enceladus-cassini-layers.zip) (5 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [640 × 640 px clear-filter view](auxiliary/cassini-clear.png).

The **640 × 640 px** RGB16 master `cassini-4-bands.png` and **640 × 640 px** CLEAR detail view `cassini-clear.png` show the 10 March 2012 encounter. The CLEAR exposure at 169,799 km and phase 16.66° sets the scale of approximately 1.02 km per pixel. Both views rotate the detector through 180°. The source sequence is in `src-images/supplement`. The 2006 cropped sequence was inspected but excluded. The NASA comparison uses the central square of the same day's PIA17182. The decade-wide map covers a different geometry and was excluded.

The main view mixes CLEAR with balanced three-channel brightness. Local contrast at three scales emphasizes the fractured surface while weighting the blur by signal to reduce brightening at the limb. Small spectral differences are enhanced in cool tones. The supporting view uses only the CLEAR measurement for its surface brightness and detail, with its own disk weight for sky suppression. Faint grain and residual colour near high-contrast boundaries can reflect registration and enhancement.

## Processing and coverage

Cassini ISS narrow-angle calibrated reflectance images come from NASA's Planetary Data System Ring-Moon Systems Node. The recipe checks each input SHA-256, reads VICAR record geometry and registers the science channels by enhanced correlation with an affine transform. The output retains the native sampling of the anchor exposure. Quoted scales use nominal six-microradian pixels and distance to the body centre. Foreshortening increases towards the limb.

IR3, GRN and UV3 provide red, green and blue respectively. These enhanced colours convey spectral contrast and cannot establish composition. White filter masks indicate measured support throughout. The grayscale layers and the direct three-channel `measured-only.png` control use a common linear divisor of 1.15, with negative samples set to zero for unsigned display. There is no upper clipping in these layers or the masters. The calibrated files retain signed values.

[Published comparison](https://science.nasa.gov/resource/a-snowball-in-space/) credited to NASA/JPL-Caltech/Space Science Institute. It supplies no image values to the output.

| Input | Band | Start UTC |
|---|---|---|
| N1710055644_1_CALIB.IMG | CLEAR | 2012-03-10T06:36:09.550 |
| N1710055677_1_CALIB.IMG | UV3 | 2012-03-10T06:36:40.624 |
| N1710055710_1_CALIB.IMG | GRN | 2012-03-10T06:37:15.403 |
| N1710055776_1_CALIB.IMG | IR3 | 2012-03-10T06:38:20.423 |

## Reproduction

Run `python.exe -I tools/combine_week4_536_543.py 543 --export` from the workshop root after restoring the recorded source files and comparison JPEG. See `processing.json` for alignment, hashes and input metadata and `image-dimensions.csv` for completed image sizes.
