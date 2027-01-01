# NGC 40 — the Bow-Tie Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Two views of NGC 40

[Optical](panstarrs-hubble-3-plus-3.png) and [Chandra plus optical](chandra-optical.png) are each 480 × 480 px. The second view overlays smoothed 0.3-0.8 keV counts from NASA/CXC.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (panstarrs):** [bow-tie-nebula-panstarrs-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.63.0/bow-tie-nebula-panstarrs-layers.zip) (2 MB). Each grayscale layer shows one stretched filter on the master image grid. The archive includes the soft X-ray map chandra.png and separate HST and Chandra records. Includes source identifiers, checksums, masks and processing notes.

A pair of bright rims frames a mottled red shell around the central star in Cepheus. Faint loops extend above and below it. The optical master covers two arcminutes at 0.25 arcsec per pixel, with north approximately up and east left. Its 480 × 480 pixels preserve the native sampling of the Pan-STARRS1 stacks.

## Optical observations

The original Hubble WFC3/UVIS subarray captures the central star and part of the inner nebula. The [Pan-STARRS1 archive](https://ps1images.stsci.edu/cgi-bin/ps1cutouts) supplies the wider field in skycell 2571.012. The g, r and i deep stacks provide the optical image. The z and y stacks were checked for coverage and registration but show additional detector artefacts. They do not contribute light to the selected composite.

The reduction reverses the archive's inverse-hyperbolic-sine encoding using BSOFTEN and BOFFSET and scales by exposure time. After sky subtraction, light noise smoothing and five limited iterations of positive deconvolution, g supplies blue. Green mixes 77% g, 16% r and 7% i. Red mixes 85% r with 15% i. A shared nonlinear stretch compresses the brightest features. This is a colour interpretation for display. It cannot separate individual emission lines or recover the true flux of saturated stars.

## Central star and quality masks

The star saturates the survey images. The registration uses a robust fit to the surviving stellar wings, taking the median position over all five survey filters. The result is (385.43, 383.10) in the zero-based 768-square working field. World coordinates set the orientation of Hubble programme 11599 visit 19. Matching the star moved the corresponding point about 1.6 Pan-STARRS pixels from the uncorrected header position. Only the central star anchors this small overlap.

F438W, F555W and F814W supply local estimates for the g, r and i cores, respectively. Their passbands and observing dates differ. The Hubble centre itself shows saturation, so these pixels establish position and visible structure only. The method integrates valid Hubble samples on a 5 × 5 subgrid and matches the survey resolution with Moffat profiles fitted to three field stars. The kernels taper radially. Local background and stellar wings set the intensity scales. The g contribution fades from radius 25 to 33 pixels, and r and i from 10.5 to 18 pixels. Missing central measurements take the full matched estimate.

A diagonal stack seam left of the star is softened using neighbouring rows in the same band. A few masked pixels in a peripheral bright star use same-band interpolation. Faint traces of the seam, colour fringes and saturation effects remain. Band masks indicate directly affected pixels. The three Hubble masks show blend weights and their layers show the matched signal on the footprint used. Overlapping masks cover 5,344 distinct positions out of 230,400 (2.32%). The uncorrected Pan-STARRS control leaves 608 positions black where at least one of g, r or i lacks a measurement. Local filtering can influence neighbouring samples.

| Survey band | Directly adjusted | Missing survey samples | Matched Hubble support |
| --- | ---: | ---: | ---: |
| g | 5,197 | 432 | 3,423 |
| r | 1,603 | 214 | 1,017 |
| i | 1,163 | 295 | 1,017 |

## Optional soft X-ray view

The [Chandra archive](https://cxc.cfa.harvard.edu/cdaftp/byobsid/1/4481/primary/) supplies the ACIS event list for observation 4481, revision N004. The optional overlay uses 0.3–0.8 keV events on chip 7, projected using the event-table sky coordinates. Within 25 arcseconds of the star, 77 events were recorded. Scaling the counts in the surrounding 25–75 arcsecond annulus by area gives 18.25 events for comparison. These low counts limit the interpretation of individual knots.

The display uses Gaussian smoothing with a standard deviation of 7.3 optical pixels (1.825 arcsec) and a display floor of 0.0038 smoothed counts per pixel. Blue highlights the soft X-ray signal over the optical shell in red. Optical stellar peaks retain much of their brightness. This is a smoothed count map without exposure correction. The optical master uses no X-ray signal.

The [published comparison](https://chandra.harvard.edu/photo/2005/n40/) combines Chandra X-rays with WIYN optical data. The review strip shows the new optical crop, the optional overlay and the published view, in that order. The framing is approximate. No comparison pixels enter the science images.

## Data and reproduction

Run the workshop environment's Python with `tools/combine_ngc40.py` from the composites-lab root after restoring the recorded source files. The private comparison also expects the Chandra reference JPEG at `panstarrs/src-images/official.jpg`. Source files include five Pan-STARRS stacks, three Hubble images and one Chandra event file. Each group has a separate SHA-256 ledger.

Optical data from the Pan-STARRS1 Surveys and public science archive, University of Hawaiʻi Institute for Astronomy, STScI and [participating institutions and funding partners](https://outerspace.stsci.edu/pages/viewpage.action?pageId=392364144). See [Chambers et al., The Pan-STARRS1 Surveys](https://arxiv.org/abs/1612.05560). Additional optical data from NASA/ESA Hubble via MAST. X-ray data from NASA/CXC. Processing by Mind Margins.

Reference credit — X-ray, NASA/CXC/RIT/J. Kastner & R. Montez. Optical, NSF/AURA/NOAO/WIYN.

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Pan-STARRS1 Surveys, from MAST/STScI; NASA/ESA Hubble Space Telescope, from MAST/STScI; NASA/CXC. Processing: Mind Margins.
