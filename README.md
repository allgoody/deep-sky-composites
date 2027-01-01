# Deep-sky colour composites

Colour composites of deep-sky fields, planetary moons and other astronomical targets, made from public observations. The [catalogue](catalogue.md) links to the images, previews and processing notes. For a full-resolution download, check the release links in the object’s README. Some catalogue links open smaller copies.

## The 600-target programme

The 600-target programme was completed with release v1.116.0. Nine composites have since been withdrawn because of the terms of their source data or pending a review of them. Six more objects keep only their Chandra X-ray view. Use the [current catalogue](catalogue.md) for available images. Supporting views and controls are listed separately in the object notes.

The final six included two Perseus infrared fields, now withdrawn, and four moons. Galileo recorded [Ganymede](objects/ganymede/README.md) and [Callisto](objects/callisto/README.md). Cassini recorded [Iapetus](objects/iapetus/README.md) and [Enceladus](objects/enceladus/README.md). The Iapetus close-up and full disk use observations from different encounters.

The [M63 artistic supplements](objects/m63/README.md#ai-generated-artwork-and-flyby) include an AI-generated wide view and a simulated 4K flight. The catalogue and the processing method below cover the observational composites only.

## The first 100

[![100 deep-sky composites arranged in a ten-by-ten grid](first-100/Deep-Sky-100-preview.jpg)](first-100/Deep-Sky-100.jpg)

[Full-resolution poster](first-100/Deep-Sky-100.jpg) / [Numbered image index and credits](first-100/README.md) / [Whirlpool Galaxy, number 100](objects/m51/README.md)

## How the images are made

Optical and infrared cameras record brightness through one filter at a time. For Chandra, we sort individual X-ray detections into energy bands. Some images also combine radio maps, survey imagery or measurements from more than one telescope. Each object’s notes describe the sources and known limitations.

- **Colour and detail.** Shorter wavelengths usually appear bluer and longer ones redder. Some images use band ratios or a clear-filter exposure to bring out surface features. These are display choices. The observational images use measured data without AI upscaling or AI colourisation.
- **Coverage.** A detector gap, saturated core or missing colour band can affect the result. The notes describe relevant corrections, remaining gaps and any use of other exposures. Where provided, masks and controls help distinguish measured coverage from the final rendering.
- **Comparisons.** References include observatory releases, matched survey views and individual measured bands. The field, date and wavelength coverage can differ. The comparison images do not supply pixels to the composites.

Earlier processing scripts were written with Claude. Later releases also used OpenAI Codex to assist with processing and checks. The notes and credits accompany each image.

## What is in an object's folder

| File | What it is |
|---|---|
| `README.md` | data sources, processing notes, limitations and release links |
| PNG files | finished images or smaller versions with separately linked native files |
| `preview-*.jpg` | browsing copies |
| `auxiliary/` | additional views, where available |

[Releases](https://github.com/allgoody/deep-sky-composites/releases) hold larger files and supporting packages. Depending on the object, these can include grayscale layers, masks, controls, source checksums and image dimensions. Display layers may have been stretched, normalized or resampled. For quantitative work, consult the original archive products.

## Credit and licence

- The credit wording for each archive is in [CREDITS.md](CREDITS.md). The data credit in an object's README must be kept with the image.
- Our processing is dedicated to the public domain (CC0 1.0). The data keep their own terms. Many images can be used freely, including commercially. Others need a credit. Images with Digitized Sky Survey, MeerKAT or Herschel data were withdrawn because those data are not free for commercial use. The terms of the Euclid images and a few others are not settled. Check [LICENSE.md](LICENSE.md) and the object's README before you use an image.
- For [Arp 251](objects/arp-251/README.md#data-attribution), [Arp 261](objects/arp-261/README.md) and [NGC 7252](objects/ngc-7252/README.md), retain the ESO and INAF VST credits, licence link and description of changes. Details: [LICENSE.md](LICENSE.md).
- For [Fleming 1](objects/fleming-1/README.md) and the [Cone Nebula](objects/cone-nebula/README.md), retain the ESO headers, programme acknowledgements, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution and descriptions of changes. For [IC 342](objects/ic-342/README.md), [NGC 6744](objects/ngc-6744/README.md) and [the Dorado Group](objects/dorado-group/README.md), keep the Euclid ERO credits and data DOI.
- Retain the NASA/ESA Hubble and Pan-STARRS1 survey acknowledgements for [Hickson Compact Group 59](objects/hickson-compact-group-59/README.md).
- Retain the Pan-STARRS1 survey acknowledgements for [NGC 7008](objects/fetus-nebula/README.md) and [NGC 40](objects/bow-tie-nebula/README.md), including the Hubble and NASA/CXC credits for NGC 40. For [H-ATLAS J142935.3-002836](objects/h-atlas-j142935-3-002836/README.md), retain the Hubble and Keck Observatory Archive credits and the programme acknowledgements.
- Keep the ESO archive credits, survey acknowledgements, original headers and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) attribution with [RCW 120](objects/rcw-120/README.md) and the [Dragon's Egg Nebula](objects/dragons-egg-nebula/README.md). Their processing notes document the changes.
- These are **not official images** of NASA, ESA, CSA, STScI or ESO, and those organisations do not endorse them.
