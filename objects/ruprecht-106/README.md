# Ruprecht 106

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [ruprecht-106-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.77.0/ruprecht-106-hubble-layers.zip) (186 MB). 2 grayscale layers, 8 masks, measured-only control, source checksums and processing notes. Includes the 3,840 × 3,513 px companion.

Hubble ACS/WFC · 4,112 × 3,762 px · 16-bit RGB · 0.05 arcsec per output pixel

This view spans 3.43 × 3.14 arcminutes across the cluster. North is 17.2° clockwise from up. The smaller companion is 3,840 × 3,513 px.

## Observations and processing

NASA/ESA Hubble ACS/WFC observations from MAST at STScI, programme 11586 (Aaron Dotter), visit 02, 4 July 2010. The visit mosaics total 2,255 s in F606W and 2,401 s in F814W. The reconstruction also uses the individual 55 s F606W and 60 s F814W frames already included in those totals. [Comparison potw2223a](https://esahubble.org/images/potw2223a/) by ESA/Hubble & NASA, A. Dotter.

The drizzled measurements share a tangent plane. A check against F606W found 3,296 matched compact sources in F814W and 1,537–1,943 in the shorter exposures. The original alignment is sufficient to retain the header transformations. A separate fit to 48 sources aligns the ESA comparison.

Both exposure lengths measure electrons per second. Near bright stars and bleed trails a feathered mask gives the short exposure more weight where it has support and the signal is consistent with the deep image. The F606W and F814W recovery masks mark 74,440 and 70,044 affected positions respectively. The short-unsupported masks show where such recovery cannot be applied. Among the deep measurements above 104 electrons per second, 195 F606W and 182 F814W positions have no corresponding short coverage. Some bright cores and bleed trails remain saturated.

The display uses F606W for blue and F814W for red, with a blended green channel. A nonlinear stretch brings out fainter stars and their halos. These colours cannot establish the chemical composition of cluster stars. Five F606W and nine F814W positions lack reliable deep measurements, at ten unique locations. The display uses nearby samples from each affected filter there. The measured-only control excludes those locations and uses the original deep data without the short-exposure blend. Restore both short drizzled files and provenance.json under hubble/src-images/supplement.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_377_414.py 377 --stage --force --prepare --level --render --export
