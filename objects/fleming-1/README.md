# Fleming 1

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (eso-fors2):** [fleming-1-eso-fors2-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/fleming-1-eso-fors2-layers.zip) (9 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control. Retain the supplied ESO headers and programme credits under CC BY 4.0.

Two red jets curl away from the luminous shell in opposite directions. The field covers the same 5.77 × 2.47 arcminutes as [ESO eso1244a](https://www.eso.org/public/images/eso1244a/). The comparison image is credited to ESO/H. Boffin. It guided the framing and colour balance only.

## Observations

The FORS2 camera on ESO’s Very Large Telescope recorded three 300-second frames of FG1 on 17 June 2010 under programme 085.D-0629(A). The Norma III chip alone covers the entire field. The local reductions use the following [ESO archive](https://archive.eso.org/) IDs.

| Exposure | Filter | Display |
| --- | --- | --- |
| FORS2.2010-06-17T23:04:49.878 | [O II], 378 nm | Blue |
| FORS2.2010-06-17T23:11:07.131 | [O III], 504 nm | Green and part of blue |
| FORS2.2010-06-17T23:16:58.882 | Hα + [N II], 660 nm | Red |

The accompanying provenance records identify five zero-second bias observations taken on 18 June and four twilight flat fields per filter obtained on 17 and 19 June. Those 17 calibration frames use the same chip, 2 × 2 binning, normal 200 kpixel/s readout, gain and 2048 × 1034 geometry as the three science frames. All 20 archived files include original and decompressed SHA-256 values. Checks on each uncompressed FITS byte stream confirmed the complete FITS checksum, data checksum and exact HDU length. The archive uses Unix compress. Restore each compressed source from its provenance URL, verify the recorded byte count and hash, then decompress it with gzip -dc to the stated expanded filename and check that hash before use.

## Processing

Each image had its median overscan level subtracted before cropping the five prescan and five overscan rows. A median bias image was subtracted from the science and flat frames. The normalized twilight flats were median combined independently in each filter, then divided into the science exposures. The field is entirely supported on one chip, with no interpolation across a detector gap.

Phase correlation against [O III] found offsets of approximately 0.07 pixels for [O II] and 0.24 pixels for Hα. The three frames therefore share their original detector grid. A vertical flip and integer crop produced a 1382 × 592 RGB16 image at about 0.252 arcsec per pixel. North is roughly 127 degrees clockwise from the top. The brightest shell gets gentle contrast enhancement where both Hα and [O III] have high signal. The result uses an asinh stretch, signal-dependent smoothing, restrained local contrast and a soft shoulder on the brightest stars. Independent monochrome layers retain the display stretches before colour mixing. These are display values, unsuitable for flux measurements.

Each band has just one long exposure. Unusually sharp positive outliers without a matching source in the other bands were treated as candidate particle hits. White pixels in the masks mark same-band 3 × 3 median replacements. The masks cover 146 pixels in [O II], 145 in [O III] and 251 in Hα, or 542 distinct locations (0.066%). Very compact features may be mistaken for particle hits and longer streaks can survive. The measured-only control applies the same display stretch without these replacements. A few foreground stars saturate in the originals.

Run `tools/combine_fleming1.py` from the workshop environment after restoring the 20 source files and their provenance. The published comparison JPEG is used solely to generate the private side-by-side view.

