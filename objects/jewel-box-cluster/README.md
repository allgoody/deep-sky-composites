# Jewel Box Cluster | NGC 4755

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [jewel-box-cluster-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.33.0/jewel-box-cluster-hubble-layers.zip) (25 MB). Each grayscale layer shows one stretched filter on the master image grid.

[ESA/Hubble heic0913a](https://esahubble.org/images/heic0913a/), released 29 October 2009, is the comparison view. Credit NASA/ESA and Jesús Maíz Apellániz (Instituto de Astrofísica de Andalucía, Spain). The JPEG is for comparison only.

## Data

Seven Hubble WFPC2 products from MAST programme 11981. Visit 05 (6 March 2009) covers F170W, F255W and F336W. Visit 06 (3 March 2009) covers F439W, F547M, F675W and F814W. Filenames and SHA-256 digests are recorded in hubble/src-images/week1-sha256.json. The two Wide Field detectors have coarser native resolution than the archived 0.045498 arcsec sampling of the drizzled products. The final image uses the archive grid spacing. North is 35.86 degrees right of up.

## Processing

Science and weight maps were projected to the reference field. Matched star patches refine alignment between filters. Small residual offsets and colour changes near bright stars can remain. Sky estimates are separate for each detector. Saturated cores, charge trails, the narrow detector join and outlying single-band hits are downweighted. Their display values use weighted smoothing of nearby samples in the same band. Bright saturated star cores are unreliable for measurement. The visible diagonal diffraction spikes come from the observations.

Seven apparent defocused pupil reflections in the left detector were suppressed using surrounding samples from each filter. See the [WFPC2 instrument handbook](https://www.stsci.edu/files/live/sites/www/files/home/hst/instrumentation/legacy/wfpc2/_documents/wfpc2_ihb.pdf#page=158). The repair includes broad signal at downweighted stellar centres and smoothing from the surrounding rim. Residual charge trails, ghosts or colour shifts may remain.

F170W through F439W contribute mainly blue, the middle filters mainly green and F675W and F814W mainly red. The nonlinear stretch and highlight rolloff are for display. The slightly trimmed 3299 × 1611 pixel master and seven stretched layers use 16 bits per channel. Run the workshop Python with `-I tools/combine_jewelbox_v2_laptop.py --layers` from composites-lab.

## Revision 2

The revised stretch lifts faint stars and strengthens warm and cool colour separation while protecting stellar cores. A low-frequency correction from opposing strips and an additional faint-background smoothing pass soften the detector join and a long readout trail. Some discontinuity remains. All processing is from the original science bands. The comparison strip shows the first version, revision 2 and the ESA/Hubble reference.

