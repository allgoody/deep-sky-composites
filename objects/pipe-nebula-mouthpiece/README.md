# DS-505 · Pipe Nebula mouthpiece

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [pipe-nebula-mouthpiece-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.112.0/pipe-nebula-mouthpiece-vst-layers.zip) (179 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes. Includes a [1,620 × 1,400 px native detail](auxiliary/vst-detail.png).

The **4040 × 4040 px** RGB16 master is `vst-3-bands.png`. The **1620 × 1400 px** detail `vst-detail.png` is an exact crop beginning at (1220, 1250), counting pixels from the top left.

## Data and comparison

ESO VST OmegaCAM, VPHAS+, programmes 177.D-3023(G). Processing by Mind Margins. The [published MPG/ESO Wide Field Imager view](https://www.eso.org/public/images/eso1233a/) is credited to ESO. Its sky metadata sets the comparison framing. No pixels from that image enter the science display.

## Method and coverage

Individual detectors were registered using their celestial WCS on a tangent grid at 0.42672 arcsec per pixel. The display grid uses twice the native pixel width. A Gaussian filter precedes resampling to limit aliasing. The outer seven pixels of each detector were excluded. Photometric zero points normalize the exposures. An overlap fit estimates detector sky offsets with a weak constraint to each frame’s lower quartile. Contributions taper at detector boundaries. Narrow low detector columns are rejected when brighter same-band measurements cover the same position. Some saturated stars, reflection halos and subtle detector background changes remain.

The display follows Barnard 59 in the Pipe Nebula. Three wide bands emphasize the change in stellar density across the dust. The i band maps to red, r to green and g to blue. The contribution of faint stars and the cloud structure is emphasized by a soft lift based on local sky measurements in i and r. The NB_659 pointing was checked separately. The control is the direct i, r and g stretch.

| Filter | Frames | Pixels without that filter |
|---|---:|---:|
| i_SDSS | 5 | 266,568 |
| r_SDSS | 5 | 163,913 |
| g_SDSS | 9 | 352 |

All 16,321,600 positions have measured support. 340,639 lack at least one band. White in the gap masks marks unavailable positions in each band before display adjustments. For the display only, a missing channel uses a scaled measurement from another available band at that pixel, adjusted for the local colour difference measured in overlapping areas. These display estimates do not establish line emission in a missing band. A narrow feather across the edges of these areas reduces visible steps. The grayscale layers and control retain zero in gaps. The colour stretches are for visualization. They are unsuitable for photometry or absolute line measurements.

## Reproduction

Restore the science frames and checksum manifests to `vst/src-images` and its `supplement` and `supplement-extra` folders, and the published comparison to `vst/src-images/official.jpg` with its source JSON. From the workshop root run

    python.exe -I tools/combine_week4_505_523.py 505 --prepare --export

The processing record lists the input digests, detector offsets, working grid and crop. The image dimensions file records the output sizes.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 177.D-3023(G). Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/65. © ESO, CC BY 4.0. Processing: Mind Margins.
