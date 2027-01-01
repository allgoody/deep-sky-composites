# DS-523 · Dark Wolf Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [dark-wolf-nebula-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.112.0/dark-wolf-nebula-vst-layers.zip) (175 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes. Includes a [1,780 × 1,580 px native detail](auxiliary/vst-detail.png).

The **4040 × 4040 px** RGB16 master is `vst-3-bands.png`. The **1780 × 1580 px** detail `vst-detail.png` is an exact crop beginning at (1050, 1070), counting pixels from the top left.

## Data and comparison

ESO VST OmegaCAM, VPHAS+, programmes 177.D-3023(E). Processing by Mind Margins. The [published VST OmegaCAM view](https://www.eso.org/public/images/eso2416a/) is credited to ESO/VPHAS+ team. Its sky metadata sets the comparison framing. No pixels from that image enter the science display.

## Method and coverage

Individual detectors were registered using their celestial WCS on a tangent grid at 0.42672 arcsec per pixel. The display grid uses twice the native pixel width. A Gaussian filter precedes resampling to limit aliasing. The outer seven pixels of each detector were excluded. Photometric zero points normalize the exposures. An overlap fit estimates detector sky offsets with a weak constraint to each frame’s lower quartile. Contributions taper at detector boundaries. Narrow low detector columns are rejected when brighter same-band measurements cover the same position. Some saturated stars, reflection halos and subtle detector background changes remain.

The field isolates the silhouette within the larger Gum 55 region. North lies to the left. The g exposures provide a measured record throughout the field. NB_659 relative to r brings out red emission, while g and r provide the stellar tones. An i pointing was inspected separately. The control is the direct NB_659, r and g stretch.

| Filter | Frames | Pixels without that filter |
|---|---:|---:|
| NB_659 | 2 | 58,065 |
| r_SDSS | 2 | 55,743 |
| g_SDSS | 3 | 0 |

All 16,321,600 positions have measured support. 72,430 lack at least one band. White in the gap masks marks unavailable positions in each band before display adjustments. For the display only, a missing channel uses a scaled measurement from another available band at that pixel, adjusted for the local colour difference measured in overlapping areas. These display estimates do not establish line emission in a missing band. A narrow feather across the edges of these areas reduces visible steps. The grayscale layers and control retain zero in gaps. The colour stretches are for visualization. They are unsuitable for photometry or absolute line measurements.

## Reproduction

Restore the science frames and checksum manifests to `vst/src-images` and its `supplement` and `supplement-extra` folders, and the published comparison to `vst/src-images/official.jpg` with its source JSON. From the workshop root run

    python.exe -I tools/combine_week4_505_523.py 523 --prepare --export

The processing record lists the input digests, detector offsets, working grid and crop. The image dimensions file records the output sizes.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 177.D-3023(E). Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/65. © ESO, CC BY 4.0. Processing: Mind Margins.
