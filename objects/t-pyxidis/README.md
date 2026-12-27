# T Pyxidis · DS-215

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [t-pyxidis-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.58.0/t-pyxidis-hubble-layers.zip) (0 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

This 368 × 368 px Hubble WFC3/UVIS view of the nova ejecta uses only observations from 30 September 2013 (13400 visit 09). The master, three layers, outlier masks and preview share this grid, approximately 0.03962 arcsec per pixel, north up. All three archive images cover the full output.

The blue/cyan layer traces F502N [O III] (2224 s), the warm layers trace F656N Hα (1300 s) and F658N [N II] (1260 s). Registration by stellar centroid corrects up to 3.5 pixels between frames. After subtracting the median of an outer annulus the display rejects isolated high outliers by comparison with the local median (white mask pixels), applies adaptive smoothing and independent asinh stretches, reduces saturation in the faintest signal and gently lifts the ejecta knots. Diffraction and some noise remain. No samples exceeded the rejection threshold, so the outlier masks are black. The bright centre is strongly compressed. Colours indicate relative structure and do not measure physical line ratios.

The [archival comparison](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13796_01_wfc3_uvis_f657n_iciq01_drc.jpg) is a crop of a separate NASA/ESA Hubble MAST preview in F657N, 10 July 2014, programme 13796. It shows the ejecta in a single filter at another epoch. The [2011 light echo sequence](https://esahubble.org/images/opo1321a/) is additional context only, credited to NASA, ESA, A. Crotts, J. Sokoloski, H. Uthas (Columbia University) and S. Lawrence (Hofstra University). Neither comparison contributes pixels to the composite.

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_pair20.py 215 --export

