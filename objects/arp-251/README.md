# Arp 251 (VV 674)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (eso-vst):** [arp-251-eso-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.23.0/arp-251-eso-vst-layers.zip) (14 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes the ESO headers and the required INAF VST and ESO attribution under CC BY 4.0.

The small group below the centre is Arp 251. Two curved galaxies face one another beside a narrow third component to their lower left. A larger disc tilted almost edge-on lies to the upper right of the group. The [ARP@VST release description](https://www.eso.org/rm/api/v1/public/releaseDescriptions/232) identifies entry 251 as the triplet VV 674. The surrounding field matches the [INAF image](https://www.media.inaf.it/2025/03/21/il-vst-rivisita-latlante-delle-galassie-di-arp/).

## Observations

OmegaCAM on the INAF VLT Survey Telescope (VST), programme 114.27TP.001, target APG 251. The science headers identify the programme and omit the principal investigator. Observing dates are UTC conversions of MJD-OBS and MJD-END. Four compressed science products total 1,107,138,240 bytes, checked on 24 December 2026. SHA-256 values are in `eso-vst/src-images/week1-sha256.json`.

| ESO Science Archive product | Band | Dates in 2024 | Exposure | Pixels |
|---|---|---|---:|---|
| ADP.2025-04-10T13:24:27.234 | g_SDSS | 21 Oct – 3 Nov | 10,800 s | 20,314 × 20,898 |
| ADP.2025-04-10T13:24:27.240 | r_SDSS | 27 Oct – 5 Nov | 7,200 s | 19,610 × 20,914 |
| ADP.2025-04-10T13:24:27.238 | NB_659 | 12 Oct | 3,600 s | 25,754 × 26,047 |
| ADP.2025-04-10T13:24:27.236 | i_SDSS | 12 Oct | 5,400 s | 19,714 × 20,958 |

## Processing

Run from the private workshop. The local filenames replace colons with underscores and end in `.fits.fz`.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_arp251_laptop.py --prepare --layers

Only a central cutout of each compressed image is decompressed. The actual FITS dimensions differ from the planning estimate. The three broad bands sample 0.2 arcseconds per pixel. NB_659 has 0.2133 arcseconds per pixel, a different field centre and a photometric zero point of 27.83. The script accounts for the zero points and pixel areas before combining the images. World coordinates map all four planes to a common north-up field centred on RA 13.4513°, Dec −13.8307°. Every plane covers this field with finite values. No supplementary weight maps were used.

Centroids at 22 to 28 shared peaks per band check the registration against r. Small corrections remove a median horizontal residual of −0.66 pixels in NB_659 and +0.20 pixels in i. A robust sky model reduces background variation and a reflection near the lower border. A five-pixel trim excludes resampling margins. The 2550 × 1590 RGB16 master covers 8.50 × 5.30 arcminutes. The script also writes a preview, four stretched grayscale layers and a copy of the input header cards to `eso-vst/out/`.

The g band contributes mainly blue, r green and amber, and i red. A small red contribution from NB_659 above the neighbouring continuum highlights narrowband excess. Bright stellar cores approach white. The display stretch uses an inverse hyperbolic sine curve with mild deconvolution on higher-signal luminance. Eight trials tested colour balance, detail, the lower reflection and a saturated foreground star. The split in that star's core is softened using a local median. A smoothed signal threshold limits the final colour and midtone boost to brighter regions, leaving the sky dark.

## Comparison and limitations

The reference places the same three galaxies below centre and shows similar blue structure along their arms. This rendering has a smoother, darker background. The seeing measured in the headers ranges from 0.575 to 0.773 arcseconds. The brightest stars retain some colour around their diffraction spikes and faint scattered light remains at the lower edge. This image is for display, unsuitable for measuring line fluxes. For a 4K frame, use the whole field or an inset of the triplet. Large magnification softens the small galaxies. Still images were checked. Motion remains untested.

## Data attribution

Based on data obtained from the ESO Science Archive Facility with DOI [10.18727/archive/99](https://doi.org/10.18727/archive/99).

Based on data collected with the INAF VST telescope at the ESO Paranal Observatory.

The [ARP@VST science products](https://archive.eso.org/cms/eso-archive-news/arp-vst-a-multi-band-imaging-survey-of-the-peculiar-galaxies-in-the-arp-catalog.htmll) are distributed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Keep these credits and the licence link with derivatives. Mind Margins cropped, registered, background-corrected, stretched and colour-combined the data. The original science files retain their headers. The accompanying `ESO-headers.txt` preserves their cards for reference.

Comparison image credit — INAF/VST, M. Spavone and R. Calvi.
