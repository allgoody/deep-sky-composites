# Abell S1063

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [abell-s1063-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.47.0/abell-s1063-hubble-layers.zip) (46 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a close-up of the arcs.

Two long, pale arcs lie to the upper left of the central galaxies. The separate detail shows this part of the cluster at the same sampling. The [ESA/Hubble comparison](https://esahubble.org/images/heic1615a/) is credited to NASA, ESA and J. Lotz (STScI). It served for visual review only.

## Observations

The seven Hubble mosaics from MAST use one visit per filter from Frontier Fields programme 14037. The ACS/WFC F606W data come from 16 October 2015, with F435W and F814W from 12 November 2015. The WFC3/IR F105W, F125W, F140W and F160W data span 24–27 April 2016. These are all seven filters in the comparison. The shorter integration here limits faint galaxies and leaves more sky grain. Variable or moving sources can differ between visits.

## Rendering

The 2,252 × 2,654 crop at 0.05 arcsecond per pixel keeps positive exposure weight in every band. North points 7.3° right of vertical. Registration starts from the world coordinates and refines each band against F814W using compact sources, with median residuals below 0.2 output pixel. The infrared sampling is coarser. The long diagonal detector boundaries have lower exposure depth.

The blue and green channels emphasize optical light, with some near-infrared contribution. Red combines F814W with the four infrared bands. The stretch lifts faint emission and compresses bright cores. The display smooths faint signals and colour more strongly than bright structure. Diffraction spikes remain visible.

The grayscale layers show the registered signals after background subtraction and a display stretch. White in the masks marks local same-filter median replacements for isolated positive spikes, including a wider rejection near detector joins. They cover at most 0.275% of any layer. The blue display also limits sharp positive deviations in F435W. Some residual faint specks and colour variations remain near detector joins. Use the science arrays for measurements.
