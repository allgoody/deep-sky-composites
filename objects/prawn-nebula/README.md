# DS-451 · Prawn Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [prawn-nebula-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.111.0/prawn-nebula-vst-layers.zip) (172 MB). 3 grayscale layers, 3 masks, measured-only control, source checksums and processing notes. Includes a [1,560 × 1,490 px native detail](auxiliary/vst-detail.png).

The **4040 × 4040 px** RGB16 master is `vst-3-bands.png`. The **1560 × 1490 px** detail `vst-detail.png` is an exact crop beginning at (1240, 1210), counting pixels from the top left.

## Data and comparison

ESO VST OmegaCAM, VPHAS+, programmes 177.D-3023(C), 177.D-3023(I), 177.D-3023(O). Processing by Mind Margins. The [published MPG/ESO Wide Field Imager view](https://www.eso.org/public/images/eso1535a/) is credited to ESO. Its sky metadata sets the comparison framing. No pixels from that image enter the science display.

## Method and coverage

Individual detectors were registered using their celestial WCS on a tangent grid at 0.42672 arcsec per pixel. The display grid uses twice the native pixel width. A Gaussian filter precedes resampling to limit aliasing. The outer seven pixels of each detector were excluded. Photometric zero points normalize the exposures. An overlap fit estimates detector sky offsets with a weak constraint to each frame’s lower quartile. Contributions taper at detector boundaries.

The composition centers on the bright IC 4628 filaments and follows the published orientation. Orange and red emphasize the narrowband signal, with blue and white from the stronger broad-band regions. The recipe enhances local contrast relative to the surrounding diffuse light. Additional overlapping exposures cover two corners of intersecting detector gaps. In NB_659, CCD 27 shows inconsistent background levels against other pointings. Overlap residuals reduce the weight of discrepant sky offsets and the recipe strongly downweights CCD 27 against other measurements. A vertical difference test detects low detector columns and rejects affected samples where a brighter overlapping exposure is available. The i pointing was inspected separately. Faint changes in background level around the upper detector boundaries, saturated stars, reflection halos and isolated column residuals may remain. The control is the direct NB_659, r and g stretch.

| Filter | Frames | Pixels without that filter |
|---|---:|---:|
| NB_659 | 5 | 132,965 |
| r_SDSS | 5 | 80,667 |
| g_SDSS | 4 | 157,578 |

All 16,321,600 positions have measured support. 300,681 lack at least one band. White in the gap masks marks unavailable positions in each band before display adjustments. For the display only, a missing channel uses a scaled measurement from another available band at that pixel, adjusted for the local colour difference measured in overlapping areas. These display estimates do not establish line emission in a missing band. A narrow feather across the edges of these areas reduces visible steps. The grayscale layers and control retain zero in gaps. The colour stretches are for visualization. They are unsuitable for photometry or absolute line measurements.

## Reproduction

Restore the science frames and checksum manifests to `vst/src-images` and its `supplement` folder, and the published comparison to `vst/src-images/official.jpg` with its source JSON. From the workshop root run

    python.exe -I tools/combine_week4_451_475_493.py 451 --prepare --export

The processing record lists the input digests, detector offsets, working grid and crop. The image dimensions file records the output sizes.

## Licence of this image

The ESO data in this image are © ESO and licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under the [ESO data access policy](https://archive.eso.org/cms/eso-data-access-policy.html). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> Based on observations collected at the European Southern Observatory under ESO programme(s) 177.D-3023(C), 177.D-3023(I), 177.D-3023(O). Based on data obtained from the ESO Science Archive Facility with DOI(s): https://doi.org/10.18727/archive/65. © ESO, CC BY 4.0. Processing: Mind Margins.
