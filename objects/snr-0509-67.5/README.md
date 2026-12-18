# SNR 0509-67.5 in the Large Magellanic Cloud

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `snr-0509-67.5-hubble-layers.zip` (10 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The thin red edge and the folds near the upper left trace a shock in hydrogen. The narrowband image records the shell in 2006. Three broad filters supply the surrounding star field from 2010. The dates match the Hubble Heritage release. This is a colour illustration rather than a single observation for measuring proper motion.

## Observations

Checked the public MAST HAP-SVM records and the drizzled SCI and WHT planes on 18 December 2026. Hubble ACS/WFC programme 11015 (PI John Hughes) supplied the hydrogen image on 28 October 2006. Programme 12326 (PI Keith Noll) used WFC3/UVIS on 4 November 2010.

| File | Seconds | Signal | Display |
| --- | ---: | --- | --- |
| `hst_12326_01_wfc3_uvis_f475w_ibkx01_drc.fits` | 1010 | Blue starlight | Blue |
| `hst_12326_01_wfc3_uvis_f555w_ibkx01_drc.fits` | 696 | Visible starlight | Green |
| `hst_11015_01_acs_wfc_f658n_j9ue01_drc.fits` | 4620 | H-alpha, also passes [N II] | Coral red |
| `hst_12326_01_wfc3_uvis_f814w_ibkx01_drc.fits` | 800 | Near-infrared starlight | Red |

## Frame and build

The 1856 × 1444 master `hubble-4-filters.png` covers about 73.5 × 57.2 arcseconds on a 0.0396 arcsecond grid. North points 24 degrees left of downward and east points 24 degrees below right. The ACS image has a coarser native scale of about 0.05 arcsec per pixel.

Use the workshop root. Place the three WFC3 products and `heic1018a-published.jpg` under `objects/snr-0509-67.5/hubble/src-images/`. The first command retrieves the extra 397,509,120-byte ACS product. The second builds the master and verifies its layer reconstruction.

```
python -I tools/fetch_0509.py
python -I tools/combine_0509.py --layers
```

All pixel intensities come from the four calibrated science images. We used the reference coordinates and star positions to align the frame. The script resamples the exposures by weight and suppresses isolated detector hits. The wide filters constrain the stellar continuum in the hydrogen channel. We smooth faint diffuse light more than bright edges, then stretch each band, add the colours and apply a mild contrast adjustment and soft highlight rolloff. The four 16-bit display layers and their quarter-resolution blur maps under `hubble/out/layers/` reproduce the master within one 8-bit step.

## Reference and limits

[Hubble spots a celestial bauble](https://esahubble.org/images/heic1018a/) was released on 14 December 2010 by NASA, ESA and the Hubble Heritage Team (STScI/AURA), with acknowledgement to J. Hughes (Rutgers University). The comparison shows our version on the left. The published field is 2942 × 2287 pixels and is reduced here to the WFC3 grid.

The star field, folded upper-left ridges, bright lower arc and faint second edge match. This version has darker sky, stronger contrast and less blue in the stars. A first pass using just the wide bands barely showed the remnant. The first hydrogen trial lifted red noise across the field, so we measured a local sky level, removed stellar continuum, adjusted smoothing and reduced ACS diffraction spikes around the three bright stars at lower right. The final pass uses coarser estimates from the same hydrogen plane where bright stars compromise the narrow filter.

The interior and upper shell still show mild mottling. Some stars have weak colour fringes and the bright trio retains diffraction spikes. The faintest stars can disappear in the noise reduction. The isolated hydrogen layer is an estimated display signal near stellar cores and is unsuitable for photometry. No continuous detector gap was visible in the stills.

## Camera

The shell is about 770 pixels across, centred near (765, 690) from the top left. Follow the ripple near (539, 441) down to the razor-thin edge near (906, 1030). Hold the full frame at a maximum of 1.5×. The 4K checks use black side margins. A brief 2× push from (240, 155) to (1680, 1235) shows more of the filaments but looks soft, particularly in the hydrogen channel. Only stills were tested.

Data: Hubble, programmes 11015 (PI John Hughes) and 12326 (PI Keith Noll), from MAST/STScI. Processing: Mind Margins.
