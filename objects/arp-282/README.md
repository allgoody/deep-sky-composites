# Arp 282 · NGC 169 and IC 1559

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble-ps1):** release file [arp-282-hubble-ps1-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.9.0/arp-282-hubble-ps1-layers.zip) (57 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Hubble + Pan-STARRS1 hybrid, 3913 × 3321 pixels. North is 161.5° clockwise from up. Scale approximately 0.05 arcsec per pixel. The sharp structure comes from one Hubble exposure stack. Four ground-based stacks supply colour at coarser resolution.

## Data

Data: NASA/ESA Hubble Space Telescope, ACS/WFC, programme 15446 (PI Julianne Dalcanton), from MAST/STScI. Colour: Pan-STARRS1 Surveys, Institute for Astronomy, University of Hawaiʻi, via STScI. Processing: Mind Margins.

Checked 2026-12-18. Hubble visit 86 observed Arp 282 on 2021-10-09, 780 s. The [MAST product](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_15446_86_acs_wfc_f606w_jdrz86_drc.fits) is `hst_15446_86_acs_wfc_f606w_jdrz86_drc.fits`. We use the SCI and WHT extensions.

The [STScI cutout service](https://ps1images.stsci.edu/) supplied 1250 × 1250 pixel FITS sections of PS1 GPC1 stacks at 0.25 arcsec per pixel. The archive filenames are `rings.v3.skycell.<cell>.stk.<band>.unconv.fits`, with each of g, r, i, z for each row below. These overlapping sections share observations. The header dates are representative stack MJDs, not single exposures. Values within a column follow g, r, i, z order.

| Skycell | Cutout centre RA, Dec (deg) | EXPTIME (s) | MJD-OBS |
| --- | --- | --- | --- |
| 1766.093 | 9.225, 23.96 | 688, 1040, 1200, 510 | 56119.891, 56330.126, 56195.903, 56120.247 |
| 1850.003 | 9.2243, 23.9919 | 774, 1120, 1290, 600 | 56088.273, 56262.600, 56195.080, 56102.792 |
| 1850.004 | 9.19, 24.023 | 688, 1120, 1110, 630 | 56021.154, 56289.757, 56075.328, 56094.695 |

| Band | Approx. wavelength | Main signal | Display role |
| --- | ---: | --- | --- |
| PS1 g | 481 nm | Blue and green starlight | Blue |
| ACS F606W | 592 nm | Broad visible light, dust silhouettes | White luminance |
| PS1 r | 617 nm | Red optical light | Green with blue |
| PS1 i | 752 nm | Far-red light | Yellow-green |
| PS1 z | 866 nm | Near infrared | Red |

## Rebuild

From the repository root, with NumPy, OpenCV, Astropy, Pillow and requests installed, run

```
python -I tools/fetch_arp282.py
python -I tools/combine_arp282.py --layers
```

The cache in `hubble-ps1/src-images/` totals 427,887,596 bytes including the comparison JPEG. The candidate master is `hubble-ps1/out/hubble-ps1-5-filters.png`. Five 16-bit greyscale display planes and a JSON recipe in `out/layers/` reconstruct the 8-bit RGB pixels exactly. Add `--reuse` to skip FITS registration when adjusting the stretch.

The [ESA/Hubble comparison](https://esahubble.org/images/potw2206a/) defines framing only. An affine fit to 117 shared features gives a median residual of 0.21 pixel. Hubble's sky coordinates align the PS1 images. We divide each stack by its exposure time, match background levels in overlaps and feather the weighted edges. All four mosaics cover the frame. The colour ratios use smoothed, sky-subtracted PS1 fluxes, with less saturation near the noise floor, highlights and the foreground star affected by mismatched seeing. The stretch and local contrast come from F606W. No colour samples from the reference, painting or AI.

## Full-size comparison and limits

The dust filaments, bridge and outer arc line up with [potw2206a](https://esahubble.org/images/potw2206a/). ESA uses DECam and SDSS colours. Our NGC 169 nucleus is more golden and IC 1559 is bluer. The outer loop is fainter. Small companions and stars have less distinct colour. Ground seeing spreads colours across tight knots and some mottling remains in the faint disc. These are display colours.

Five passes addressed a nearly horizontal trail near y = 2000, excess saturation and cosmic rays in the low-weight ACS strip, faint colour noise, a readout streak beneath a cosmic ray and a coloured ring around the bright foreground star. Subtracting a locally measured cross-section worked better for the trail than a constant row offset because it brightens towards the right edge. Same-band neighbours replace isolated weight holes and cosmic-ray defects. Faint residuals may remain. The star retains its short vertical saturation bleed. A few faint sky specks are ambiguous in this single Hubble band.

Full-size comparisons are in `out/crops.jpg`. The two 4K **still** checks in `out/checks.jpg` show the wide frame and a 1.33× push from a 2880 × 1620 crop starting at (345, 852). Stay at or below this push. NGC 169's dust lane passes (1300, 1890), IC 1559 lies near (1390, 1300), and the star near (2322, 2055) is best kept away from the centre.

## Credits and use

See [MAST data use](https://archive.stsci.edu/publishing/data-use) and [full mission acknowledgements](https://archive.stsci.edu/publishing/mission-acknowledgements). STScI is operated by AURA for NASA under NAS 5-26555. Retain the PS1 attribution when sharing. References include [Chambers et al. (2016)](https://arxiv.org/abs/1612.05560) and [Waters et al. (2016)](https://arxiv.org/abs/1612.05245).

We acknowledge the PS1 survey and archive partners, including Hawaiʻi's Institute for Astronomy, the Pan-STARRS Project Office, the Max Planck Society and its astronomy and extraterrestrial physics institutes, Johns Hopkins, Durham, Edinburgh, Queen's University Belfast, Harvard-Smithsonian CfA, Las Cumbres Observatory, Taiwan's National Central University, STScI, Maryland, ELTE, Los Alamos National Laboratory and the Gordon and Betty Moore Foundation. NASA's Planetary Science Division supported PS1 under NNX08AR22G and NSF under AST-1238877.

Comparison image only — ESA/Hubble & NASA, J. Dalcanton, Dark Energy Survey, DOE, FNAL/DECam, CTIO/NOIRLab/NSF/AURA, SDSS. Acknowledgement: J. Schmidt. [ESA/Hubble image terms](https://esahubble.org/copyright/).

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Pan-STARRS1 Surveys, from MAST/STScI; NASA/ESA Hubble Space Telescope, from MAST/STScI. Processing: Mind Margins.
