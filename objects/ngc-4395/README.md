# NGC 4395

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ngc-4395-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.86.0/ngc-4395-hubble-layers.zip) (264 MB). 6 grayscale layers, 12 masks, measured-only control, source checksums and processing notes. Includes a [1,520 × 1,520 px view of the nucleus](auxiliary/hubble-6-filters-detail.png).

Week 3 · DS-410 · Hubble WFC3/UVIS

NASA/ESA Hubble Space Telescope. LEGUS GO 13364 visit 50, PI Daniela Calzetti, and GO 13773 visit 26, PI Rupali Chandar, via MAST at STScI.

The frame follows the second field across the active nucleus and one side of the disc. It does not cover the whole spiral. The field includes a compact nucleus and nearby emission regions in the lower left. The accompanying hubble-6-filters-detail.png (1,520 × 1,520 px) is an unscaled crop at x = 0, y = 1,980 in the master.

F275W, F336W and F438W trace young stars in blue, F555W supplies green and F814W supplies red. Excess F657N signal after a broad-band continuum estimate emphasises Hα and nearby nitrogen emission in pink. These are display colours. I aligned F657N to F814W on 2,064 common sources, with a median residual of 0.32 pixels. The white outlier masks flag negative outliers and discrepant bright samples. Local same-band smoothing supports the display at rejected samples. Some diffraction patterns and saturated star cores remain.

The independent survey comparison comes from the [Pan-STARRS1 archive at STScI](https://ps1images.stsci.edu/cgi-bin/ps1cutouts). It contains a thin instrumental line and has coarser sampling than Hubble.

The [Pan-STARRS1 g, r and i comparison](https://panstarrs.stsci.edu/) is credited to Pan-STARRS1 Surveys via STScI (g, r, i). It supplies no image values to the composite. The paired preview shows our result at left and the published view at right.

## hubble-6-filters.png · 3944 × 3844 px

16-bit RGB PNG at 0.03962 arcsec per pixel. The unsupported masks show missing or rejected samples in white. The corresponding measured-only control excludes 84,436 pixels without complete band coverage. Of these, 0 lack a measurement in every band.

| Band | Science products | Excluded pixels |
| --- | --- | ---: |
| F275W | [hst_13364_50_wfc3_uvis_f275w_icdm50_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13364_50_wfc3_uvis_f275w_icdm50_drc.fits) | 18,748 |
| F336W | [hst_13364_50_wfc3_uvis_f336w_icdm50_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13364_50_wfc3_uvis_f336w_icdm50_drc.fits) | 7,914 |
| F438W | [hst_13364_50_wfc3_uvis_f438w_icdm50_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13364_50_wfc3_uvis_f438w_icdm50_drc.fits) | 15,328 |
| F555W | [hst_13364_50_wfc3_uvis_f555w_icdm50_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13364_50_wfc3_uvis_f555w_icdm50_drc.fits) | 2,267 |
| F657N | [hst_13773_26_wfc3_uvis_f657n_icnk26_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13773_26_wfc3_uvis_f657n_icnk26_drc.fits) | 21,140 |
| F814W | [hst_13364_50_wfc3_uvis_f814w_icdm50_drc.fits](https://mast.stsci.edu/api/v0.1/Download/file?uri=mast:HST/product/hst_13364_50_wfc3_uvis_f814w_icdm50_drc.fits) | 21,074 |

SHA-256 `514c961b8163195aa36eaa449bdb2c3ae16275f9e594f319f8b867e70de9af65`

## Reproduction

Run `tools/combine_week3_410.py 410 --stage --prepare --render --export` from the workshop root with the archived science inputs restored. The input manifests identify each archive product and hash. The registration and levels files describe the geometry and stretches. The layers are individually stretched 16-bit display images. Use the original FITS files for photometry.
