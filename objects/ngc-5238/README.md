# NGC 5238

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-5238-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.78.0/ngc-5238-hubble-layers.zip) (81 MB). 5 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Warm arcs show relative F606W excess over a combination of F438W and F814W. No dedicated H-alpha image was used.

Hubble WFC3/UVIS and ACS/WFC · **2630 × 2360 px** · 16-bit RGB · 0.03962 arcsec per output pixel

This view covers 104.2 × 93.5 arcseconds of the dwarf galaxy, including the central stellar associations and the curved southern structure. North lies 76.2° left of vertical. The [published Hubble panorama potw2429a](https://esahubble.org/images/potw2429a/) has a wider field than the available science footprints. The comparison uses a matching crop aligned on 152 compact sources. Credit to ESA/Hubble & NASA, F. Annibali. The comparison contributes no pixels to the reconstruction.

## Observations

NASA/ESA Hubble via MAST at STScI. GO 13364 visit 63 (D. Calzetti) supplies F275W, F336W and F438W. GO 10905 visit 19 (R. Tully) supplies F606W and F814W, with 946 and 1158 seconds respectively. GO 17140 visits 09 and 10 (F. Annibali) supply deeper integrations of the same two optical filters, 6912 seconds each.

## Coverage and colour

The WCS projection preserves the WFC3 sampling. ACS data have coarser native pixels. Fits to compact sources align the exposures to F606W. In each optical filter we offset the deeper exposure using the median difference in well-covered overlap, then combined the visits using relative drizzle weights with a factor of six for the deeper exposure. The earlier ACS data bridge gaps in the deeper set. Masks with a deep suffix show where the longer exposures contribute.

Both optical filters cover every output position. At 372,718 positions (6.0%), primarily at the upper left, one or more short-wave channels lack support. The short-wave contribution fades into the measured optical colours over 125 pixels at the footprint boundary. The five-layer control is black at incomplete positions. Individual unsupported and outlier masks mark affected positions in white. Isolated anomalous peaks are suppressed with a local median in the display.

The display uses a nonlinear stretch on the optical light and emphasises ultraviolet and blue signals around young stars. Warm arcs represent a smoothed relative excess of F606W over a weighted combination of F438W and F814W. F606W includes H-alpha along with continuum and other lines. This broad-band colour proxy cannot isolate H-alpha or quantify line flux. Variations in stellar colour and dust can also contribute.

## Reproduction

The inputs ledger contains archive URLs, checksums and overlap offsets. Restore the three GO 13364 FITS products, prefetch-provenance.json and official.jpg under hubble/src-images. Place the four ACS products and provenance.json in its supplement subfolder. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_389_412_413.py 389 --stage --force --prepare --level --render --export
