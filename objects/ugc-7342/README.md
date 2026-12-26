# UGC 7342

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ugc-7342-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.56.0/ugc-7342-hubble-layers.zip) (23 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

The 1,529 × 1,424 px RGB16 image shows irregular filaments near the active galaxy and the bright compact source below it. The field follows [Hubble release heic1507e](https://esahubble.org/images/heic1507e/), credited to NASA, ESA and W. Keel (University of Alabama, USA). All composite pixels derive from Hubble programme 12525 observations archived at MAST.

## Observations

- WFC3/UVIS visit 08 on 3 May 2012. F621M (1,312 seconds) and F763M (1,212 seconds) supply the continuum.
- ACS/WFC on 7 January 2013. The FR505N (2,700 seconds) and FR716N (2,546 seconds) ramp-filter mosaics come from Hubble Advanced Products skycell p1970x03y08. They emphasize redshifted [O III] and the H-alpha plus [N II] blend respectively.

Exposure-weighted reprojection uses a grid near 0.0396 arcsec per pixel. Compact sources constrain the registration of each instrument relative to the reference field. The line colours use a nonlinear stretch of excess light over the continuum. Green emphasizes oxygen and red the hydrogen and nitrogen blend. Smoothing reduces faint fluctuations. These are display colours. Neither the line intensities nor the ratios support quantitative use.

## Coverage and controls

The two WFC3 bands cover the full image. The FR505N and FR716N layers omit 7 and 740 weak or missing samples respectively. The composite uses available light there. White in each filter mask marks omitted positions, which appear black in the corresponding monochrome layer. The four layers retain the original registered signals before display corrections.

Two oval reflections in F621M and F763M overlap the filaments to the lower left of the nucleus. The display subtracts a smooth estimate of the positive excess from each continuum band using the measured annular brightness relative to adjacent sky. Both ACS line signals remain independent. White in the continuum-ghosts mask marks the 42,750 affected pixels (1.96%), including the transition. Slight differences in grain may remain.

The four spike masks identify isolated positive excursions replaced by a local same-band background estimate after checks against the other exposure from each instrument. Some real compact features could be attenuated, and some detector specks remain. The 1,529 × 1,424 px measured-only control retains the reflections and outliers.
