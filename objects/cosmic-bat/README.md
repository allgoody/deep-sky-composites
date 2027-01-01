# DS-475 · Cosmic Bat

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [cosmic-bat-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.111.0/cosmic-bat-vst-layers.zip) (38 MB). 4 grayscale layers, 4 masks, measured-only control, source checksums and processing notes. Includes a [850 × 715 px native detail](auxiliary/vst-detail.png).

The **1682 × 1640 px** RGB16 master is `vst-4-bands.png`. The **850 × 715 px** detail `vst-detail.png` is an exact crop beginning at (432, 238), counting pixels from the top left.

## Data and comparison

ESO VST OmegaCAM, Orion survey, programmes 096.C-0730(A). Processing by Mind Margins. The [published VLT/FORS2 view](https://www.eso.org/public/images/eso1904a/) is credited to ESO. Its sky metadata sets the comparison framing. No pixels from that image enter the science display.

## Method and coverage

Individual detectors were registered using their celestial WCS on a tangent grid at 0.21336 arcsec per pixel. The sampling matches the native OmegaCAM pixel scale. The outer seven pixels of each detector were excluded. Photometric zero points normalize the exposures. An overlap fit estimates detector sky offsets with a weak constraint to each frame’s lower quartile. Contributions taper at detector boundaries.

The field follows the published orientation around NGC 1788 and trims the incomplete top edge. Two visits in each broad band and three NB_659 visits supply all four bands throughout this crop. In the first NB_659 exposure a broad reflection affects the left side. The recipe rejects the first 570 output columns from that exposure and uses the two overlapping pointings. It also excludes four localized detector column defects, one per affected exposure. The individual rectangles are recorded in the processing file. The g measurement supplies high-frequency dust contrast. A blend of i and narrowband contributes warm tones, r contributes green, and g contributes blue. Local smoothing is strongest on the faintest dust. A median filter suppresses negative outliers in the display only. Faint residual colour mottling, saturation and stellar diffraction spikes remain. The control is the direct i, r and g stretch.

| Filter | Frames | Pixels without that filter |
|---|---:|---:|
| NB_659 | 3 | 0 |
| r_SDSS | 2 | 0 |
| i_SDSS | 2 | 0 |
| g_SDSS | 2 | 0 |

All 2,758,480 positions have measured support. 0 lack at least one band. White in the gap masks marks unavailable positions in each band before display adjustments. The grayscale layers and control retain zero in gaps. The colour stretches are for visualization. They are unsuitable for photometry or absolute line measurements.

## Reproduction

Restore the science frames and checksum manifests to `vst/src-images` and its `supplement` folder, and the published comparison to `vst/src-images/official.jpg` with its source JSON. From the workshop root run

    python.exe -I tools/combine_week4_451_475_493.py 475 --prepare --export

The processing record lists the input digests, detector offsets, working grid and crop. The image dimensions file records the output sizes.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 096.C-0730(A). © ESO, CC BY 4.0. Processing: Mind Margins.
