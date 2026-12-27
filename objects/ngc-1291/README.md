# NGC 1291 nucleus – dust lanes in the central 35 arcseconds

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [ngc-1291-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.58.0/ngc-1291-hubble-layers.zip) (5 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control.

NASA/ESA Hubble, ACS/WFC. The [STScI/MAST visit preview](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_10402_04_acs_wfc_total_j96r04_drc.jpg) is a grayscale archive comparison with substantial white clipping around the nucleus. It contributes no pixels to the reconstruction. The locator shows this central crop within the larger pointing.

## Field and exposures

The planned LEGUS programme 13364 visit 87 covers separate off-centre regions in ACS and WFC3. The four matched filters here come from programme 10402 visit 04 on 4 August 2005, which includes the [catalogued nucleus](https://simbad.harvard.edu/simbad/sim-id?Ident=NGC++1291). The acquisition footprint was checked around the survey coordinate. The rendered field was recentered on the nucleus at RA 49.32741°, Dec −41.10795°, then cropped asymmetrically to include the adjacent dust lanes. North lies 26° to the left of vertical. The 700 × 700 master samples 0.05 arcsec per pixel.

F435W (1,400 s) supplies blue, F555W (750 s) green and F814W (700 s) red. F658N (1,600 s) enhances red where narrowband light exceeds the local broad-band mix. Its passband includes emission and continuum. Point-like narrowband residuals need independent verification.

## Saturation and processing

The very bright nucleus loses 62 F814W samples. Other bands have complete coverage. In the display only, the measured F555W profile scaled to the nearby red light supplies the central brightness, tapering from 11 to 25 pixels radius. The weight mask shows that adjustment, and the missing-data mask records unsupported F814W samples separately. The independent measured-only control excludes the estimate. The red layer preserves missing samples as black.

The recipe projects science and weight images together, applies a logarithmic stretch, strengthens dust contrast at several scales and gently rolls off the highlights. Colour and contrast are for display. Rebuild from the verified workshop files using `python -I tools/combine_nuclei20.py 161 --stage --force --render --export`. Input product IDs, exposure metadata and SHA-256 digests are retained.

