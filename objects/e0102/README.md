# E0102 (1E 0102.2-7219), Small Magellanic Cloud

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `e0102-hubble-layers.zip` (7 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The oxygen-rich shell occupies roughly 800 pixels of this 1440 × 1200 field. The curved bright streak at lower left and the red ribbon above it trace different parts of the expanding gas. North is up and east is left. The native scale is 0.03962 arcseconds per pixel, covering 57.1 × 47.5 arcseconds.

## Observations

Hubble WFC3/UVIS programme 13378, PI Dan Milisavljevic. Checked the cached MAST combined products on 18 December 2026. Dates, integrations and pivot wavelengths follow DATE-OBS, EXPTIME and PHOTPLAM in the FITS headers. Five filters cover the entire crop. No pixel has less than 5% of the median weight in any selected filter.

| Product | Date in May 2014 | Seconds | Pivot nm | Display role | RGB × level |
| --- | --- | ---: | ---: | --- | --- |
| hst_13378_03_wfc3_uvis_f467m_icbq03_drc.fits | 14 | 1362 | 468.26 | Blue stellar continuum | (0.22, 0.42, 1) × 0.75 |
| hst_13378_02_wfc3_uvis_fq492n_icbq02_drc.fits | 13 | 2665 | 493.34 | Blue-violet, approaching oxygen | (0.47, 0.40, 1) × 1.075 |
| hst_13378_02_wfc3_uvis_f502n_icbq02_drc.fits | 13 | 2753 | 500.96 | Green, central oxygen band | (0.34, 1, 0.625) × 0.80 |
| hst_13378_02_wfc3_uvis_fq508n_icbq02_drc.fits | 13 | 2665 | 509.11 | Red, receding oxygen | (1, 0.12, 0.068) × 1.38 |
| hst_13378_03_wfc3_uvis_f665n_icbq03_drc.fits | 14 | 2865 | 665.59 | Red stellar component | (1, 0.30, 0.16) × 0.50 |

[Banovetz et al., Figure 1](https://esahubble.org/static/archives/releases/science_papers/heic2102/heic2102a.pdf) describe how the three oxygen bands sample Doppler-shifted [O III] 5007. The approximate boundaries are −2000 and +2500 km/s. Colours mix in projection. The stretched display layers are unsuitable for velocity measurements or photometry. F665N can include line emission, so we use only its compact component detected in both star bands.

## Build

Place the five files and the ESA comparison image as `heic2102a-published.jpg` under `objects/e0102/hubble/src-images/`. From the workshop root run `python -I tools/combine_e0102.py --layers`. Add `--reuse` only with unchanged registration and cached arrays.

The script registers each band to F467M using sky coordinates and 222–272 stars. Median residuals are below 0.09 pixel. The smaller quadrant detectors limit the common footprint. The two stellar bands separate compact sources from diffuse emission and reduce the influence of paired filter reflections near the southern edge. We suppress isolated bright outliers, smooth the faintest signal over larger areas and compress the brightest knots. Local contrast and a soft shoulder complete the image. No published colour pixels enter the master.

The master is `hubble-5-filters.png`. Five 16-bit display layers, their blur maps and the JSON recipe in `hubble/out/layers/` reconstruct it within one 8-bit level, with differences in seven channel samples.

## Comparison and limits

[ESA/Hubble heic2102a](https://esahubble.org/images/heic2102a/) by NASA, ESA, J. Banovetz and D. Milisavljevic (Purdue University) uses seven filters. The comparison sheet places our image on the left and the registered release on the right, trimming 20 pixels above and below both fields. The release includes two more red bands, F657N and F673N. Our centre is brighter blue-cyan, the background darker, the knots softer and the faint halo less visible. At native scale some grain remains in the upper red ribbon. The bright star at (1297, 886) has a clipped core, diffraction spikes and a faint reddish halo. Some faint stars are missing and there is slight colour mottling near the edges.

Follow the curved filament from approximately (465, 515) towards (705, 875) and the red ridge around (760, 420), measured from the top left. The 4K checks centre the image with margins. Use at native scale or up to 1.5× for a hold. The 1.8× test shows softer knots and visible grain, so reserve that scale for a brief move. Motion has not been tested.

## Credit

Data from NASA/ESA Hubble, programme 13378 (PI D. Milisavljevic), via MAST/STScI. Processing by Mind Margins.
