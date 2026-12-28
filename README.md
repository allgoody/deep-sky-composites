# Deep-sky colour composites

Colour images of nebulae and other deep-sky objects, built from public observations by Hubble, Webb, WISE, Euclid, Chandra and the INAF VST at ESO Paranal. Each image comes with the data it was made from, the colour given to each filter, and its known defects.

The list of images is in [catalogue.md](catalogue.md). Each object has its own folder in `objects/`.

The [M63 artistic supplements](objects/m63/README.md#ai-generated-artwork-and-flyby) include an AI-generated wide view and a simulated 4K flight. The catalogue and the processing method below cover the observational composites only.

## The first 100

[![100 deep-sky composites arranged in a ten-by-ten grid](first-100/Deep-Sky-100-preview.jpg)](first-100/Deep-Sky-100.jpg)

[Full-resolution poster](first-100/Deep-Sky-100.jpg) / [Numbered image index and credits](first-100/README.md) / [Whirlpool Galaxy, number 100](objects/m51/README.md)

## How the images are made

Optical and infrared cameras record brightness through one filter at a time. For Chandra, we sort individual X-ray detections into energy bands. A colour image is made by combining several of those exposures.

- **One display colour per filter, in wavelength order:** the shortest wavelength is shown bluest, the longest reddest. A narrow filter records the light of one gas (for example oxygen at 501 nm), so each colour in the picture stands for something real. Each object's README says which.
- **All colour comes from the exposures.** Nothing is painted. No colour is invented for a single grey image, and no AI colourisation or AI upscaling is used. No detail is added.
- **Cleaning removes only the instrument:** cosmic-ray hits, detector gaps, seams and banding, saturated star cores, the telescope's glow around bright stars. Nothing in the sky is removed.
- **Each image was compared with the observatory's own published picture of the same data,** at full size. Where ours differs or has defects, the README says so.

The processing scripts were written with Claude, an AI model by Anthropic, and every image was checked against the observatory’s published picture.

Colours in these images are a choice, as they are in the observatories' press images: another palette would be just as valid, as long as each filter keeps one colour.

## What is in an object's folder

| File | What it is |
|---|---|
| `README.md` | telescope, instrument, programme number and lead scientist, observation date, the filters and the colour given to each, how it was made, the published image it was compared with, known defects |
| `<telescope>-<what>.png` | the full-resolution image |
| `preview-<...>.jpg` | a small version for browsing |

Large files are not kept in git. They are attached to this repository’s releases and listed in each object’s README: the filter layers of each image (one grey picture per filter, with the colours and steps to rebuild the image from them), and the full-size version of any image over 100 MB.

## Credit and licence

- The credit wording for each archive is in [CREDITS.md](CREDITS.md). The data credit in an object's README must be kept with the image.
- Our processing is dedicated to the public domain (CC0 1.0): use the images freely, including commercially. For [Arp 251](objects/arp-251/README.md#data-attribution), [Arp 261](objects/arp-261/README.md) and [NGC 7252](objects/ngc-7252/README.md), retain the ESO and INAF VST credits, licence link and description of changes. Details: [LICENSE.md](LICENSE.md).
- For [Fleming 1](objects/fleming-1/README.md) and the [Cone Nebula](objects/cone-nebula/README.md), retain the ESO headers, programme acknowledgements, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution and descriptions of changes. For [IC 342](objects/ic-342/README.md), [NGC 6744](objects/ngc-6744/README.md) and [the Dorado Group](objects/dorado-group/README.md), keep the Euclid ERO credits and data DOI.
- Retain the NASA/ESA Hubble and Pan-STARRS1 survey acknowledgements for [Hickson Compact Group 59](objects/hickson-compact-group-59/README.md).
- Retain the Pan-STARRS1 survey acknowledgements for [NGC 7008](objects/fetus-nebula/README.md) and [NGC 40](objects/bow-tie-nebula/README.md), including the Hubble and NASA/CXC credits for NGC 40. For [H-ATLAS J142935.3-002836](objects/h-atlas-j142935-3-002836/README.md), retain the Hubble and Keck Observatory Archive credits and the programme acknowledgements.
- Keep the ESO archive credits, survey acknowledgements, original headers and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution with [RCW 120](objects/rcw-120/README.md) and the [Dragon's Egg Nebula](objects/dragons-egg-nebula/README.md). Their processing notes document the changes.
- These are **not official images** of NASA, ESA, CSA, STScI or ESO, and those organisations do not endorse them.
