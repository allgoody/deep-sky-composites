# Gum 15

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

**Gum 15 credit** — © ESO, [ESO Science Archive Facility](https://archive.eso.org/), programmes 290.A-5186(B) and 60.A-9020(A), MPG/ESO 2.2-m telescope, Wide Field Imager, La Silla. Mind Margins calibrated, registered, stacked, cropped, repaired and colour-combined the exposures. Keep this credit, the description of changes and the [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) with the images and layers under the [ESO archive policy](https://archive.eso.org/cms/eso-data-access-policy.html). The source FITS files retain their original headers and are available through the archive using the identifiers in selection.json.
- **Filter layers (eso-wfi):** [gum-15-eso-wfi-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.38.0/gum-15-eso-wfi-layers.zip) (74 MB). Each grayscale layer shows one stretched filter on the master image grid. Depth maps count exposures from 0 to 7. White repair masks show interpolated charge trails. Only the broadband layers contribute at 28 samples without H-alpha coverage.

This 4190 × 3460 colour composite shows the bright gas and dark lanes of Gum 15. The field spans about 33.2 × 27.4 arcminutes at 0.476 arcseconds per pixel. North is nearly down and east is to the right, following [ESO’s view of Gum 15](https://www.eso.org/public/images/eso1420a/). The ESO image is credited to ESO and served only as a framing and comparison reference.

## Observations

Based on observations collected at the European Organisation for Astronomical Research in the Southern Hemisphere, La Silla, under programme 290.A-5186(B), with calibrations from 60.A-9020(A). Instrument — Wide Field Imager (WFI) on the MPG/ESO 2.2-m telescope. Source — [ESO Science Archive Facility](https://archive.eso.org/).

On 29 March 2013 WFI recorded seven dithered exposures of approximately 300 seconds per filter. The reduction uses all 21 science images, ten same-day bias images and five same-day screen flats per band, all in normal readout mode with 1 × 1 binning. The 46 compressed raw files total 4,109,791,422 bytes.

| Layer | WFI filter | Display role | Saturation repair pixels |
|---|---|---|---:|
| B | BB#B/123_ESO878 | Blue light and stellar haloes | 50,442 |
| Rc | BB#Rc/162_ESO844 | Warm continuum and stellar detail | 61,609 |
| Halpha | NB#Halpha/7_ESO856 | Red emission | 2,265 |

## Reduction and limitations

After serial offset subtraction and trimming, each of the eight detectors received its own median bias and filter-specific flat correction. All CCDs shared the same normalisation per flat exposure to preserve relative sensitivity. Star centroids were fitted to [ESA/Gaia DR3](https://www.cosmos.esa.int/web/gaia/data-release-3) positions propagated to the observing epoch where proper motions were available. The 168 quadratic detector fits yielded 18,495 matches including repeated observations, with a median per-detector residual of 0.21 native pixels. This work used data from ESA’s Gaia mission processed by the Gaia Data Processing and Analysis Consortium (DPAC), accessed via CDS VizieR.

The reduction averages 2 × 2 pixels before reprojection, adjusts relative sky offsets and detector gradients from overlaps and rejects outliers before averaging the dithers. A robust broad sky fit excludes the bright central region. The RGB rendering further limits negative background residuals and applies noise-dependent smoothing, separate stretches for diffuse light and compact stars, and a soft highlight roll-off. The three 16-bit grayscale layers show each corrected band on an asinh stretch.

- Each 8-bit coverage PNG records the number of contributing exposures before outlier rejection as integer values 0–7. The files look nearly black when viewed without stretching. B and Rc cover every sample. Halpha lacks 28 pixels, where its layer is zero and RGB uses only the two broadband measurements.
- The repairs masks mark narrow saturated charge trails and their immediate margins in white. These samples were interpolated from neighbours in the same band. Bright stellar cores remain saturated and some reflections and streaks survive.
- The narrow central dark ridges persist across dithers while chip gaps move. They are retained. The faint outskirts can still show residual gradients or detector boundaries. The stretched images are intended for display and cannot support photometry.

## Reproduction

The source inventory in `selection.json` lists the original ESO identifiers and filter metadata. `week1-sha256.json` identifies the compressed files by SHA-256. Each identifier follows `https://dataportal.eso.org/dataPortal/file/`. Local filenames replace colons with underscores and append `.fits.Z`. All FITS checksums and data sums passed verification.

From the workshop root, place both inventories under `objects/gum-15/eso-wfi/src-images/`, then run `python -I tools/fetch_gum15_laptop.py`. Save this [Gaia DR3 field query](https://vizier.cfa.harvard.edu/viz-bin/asu-tsv?-source=I%2F355%2Fgaiadr3&-c=131.239+-41.2507&-c.rd=0.538&-out=RA_ICRS%2CDE_ICRS%2CpmRA%2CpmDE%2CGmag%2CBP-RP&Gmag=%3C17.5&-out.max=80000) as `gaia.tsv` beside the inventories (2,949 sources). Run `python -I tools/combine_gum15_laptop.py --all` using a fresh reduction cache. The rendering uses the WFI exposures alone for image intensity and colour.
