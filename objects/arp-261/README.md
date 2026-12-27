# Arp 261

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (eso-vst):** [arp-261-eso-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.59.0/arp-261-eso-vst-layers.zip) (12 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums and processing notes. The ZIP includes the ESO headers and the required INAF VST and ESO attribution under CC BY 4.0.

This interacting pair of galaxies shows a diffuse bridge and bright knots within both galaxies. The 1,735 × 2,099 px RGB16 portrait is sampled at 0.2 arcsec per pixel. The comparison [ESO eso0911a](https://www.eso.org/public/images/eso0911a/) is a 2009 release from VLT/FORS2 using a different instrument, set of passbands and epoch. Its moving sources, seeing and foreground star profiles differ. Credit ESO. The comparison was used for framing and registration checks only.

## Observations

The OmegaCAM science headers identify the field as MCG-02-38-017 in INAF VST programme 114.27TP.001. The four pipeline science images from the [ARP_VST collection](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) total 1,095,062,400 bytes. Product identifiers share the prefix ADP.2026-11-19T13:47:15.

| Suffix | Filter | Exposure (s) | Native pixels |
|---|---|---:|---|
| 568 | g_SDSS | 9,000 | 19,721 × 21,186 |
| 574 | r_SDSS | 8,999.599 | 19,518 × 21,137 |
| 572 | NB_659 | 41,099.598 | 26,803 × 26,308 |
| 570 | i_SDSS | 26,999.598 | 19,460 × 21,148 |

## Display

A local WCS transform maps just the required FITS sections to a common grid. The median offsets of 42–48 compact sources against r were below 0.1 pixel on each axis. All four planes have finite samples throughout the crop. No additional detector weight maps were used. The rendering subtracts an outer-field sky level and smooths weaker signals. The g, r and i images supply broadband colour. NB_659 excess over r adds a restrained red accent. A signal-dependent midtone lift helps trace the faint connection between the two galaxies. Diffraction and colour fringes at the bright lower star remain. The display scale is illustrative and cannot support photometry.

From the private workshop run `tools/combine_arp261_laptop.py --prepare --layers`. Windows input names replace colons with underscores. The input hashes and archive URLs accompany the four stretched layers.

## Attribution

Based on data obtained from the ESO Science Archive Facility with DOI [10.18727/archive/99](https://doi.org/10.18727/archive/99).

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

The ESO science products are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Mind Margins cropped, registered, background-corrected, stretched and combined the four bands. Preserve these credits, the licence link and the original file headers with redistributed data. The accompanying ESO-headers.txt contains the archived header cards.
