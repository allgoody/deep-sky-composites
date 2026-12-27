# Cone Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (eso-vlt):** [cone-nebula-eso-vlt-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.61.0/cone-nebula-eso-vlt-layers.zip) (24 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control. Retain the supplied ESO headers and programme credits under CC BY 4.0.

VLT FORS2 · 1,639 × 1,682 px · 16-bit RGB · DS-240

The blue illuminated rim follows Hα at 660 nm. Sulphur emission at 677 nm contributes to the warmer column and the stars. Green combines the lines. The image is a two-band colour interpretation of the January 2022 exposures, covering about 6.9 × 7.1 arcminutes. North points 10.4° left of vertical.

## Observations and processing

We used raw observations of both MIT/LL chips on 10 and 11 January 2022. The archive record retains 62 science CCD files, 12 biases and 20 sky flats. We rejected the first three high-background Hα pointings on both chips. The other 56 science files span six long Hα and twelve long [S II] pointings plus five short pointings per filter. Nominal exposure times were 120 and 12 s in Hα, 200 and 20 s in [S II].

The reduction subtracts the overscan level, trims the scan rows and applies a median bias and normalised median flat for each detector, using filter-specific flats. We used matched stars to register the dithers to the geometry of [ESO's published field](https://www.eso.org/public/images/eso2215a/). Only positions from that image enter the fit. All image intensities come from the observations. The affine fits have subpixel RMS residuals. After robust gain and offset matching, the stack rejects low-response frames and outliers, then levels the detector overlap. Dithers cover the chip gap. Small variations in noise, stellar halos and internal reflections remain. A local contrast stretch enhances diffuse structure and a shoulder limits highlights. These are display products.

## Exposure masks and control

The short exposures supply 380 Hα and 1,344 [S II] samples where the long exposures reach a detector limit or lack valid coverage. White pixels in each short mask locate these substitutions. At 17 Hα and 112 [S II] positions no reliable short value remained after the saturation check. Their union is 112 pixels, about 0.0041% of the image. The primary marks these bright stellar cores white for display without inferring core structure. The measured-only control leaves them black. The saturated masks mark them in white per band. The two 16-bit greyscale layers are stretched separately, with those unresolved samples black in the affected band.

## Reproduction and credits

The original observations, detector headers, SHA-256 records and registration transforms are listed with the project. Run `tools/combine_cone_forS2.py --cal --combine --render --export` with the original compressed FITS files and provenance in the designated source folder. The optional `--register` step recomputes alignment from star positions if the reference JPEG is present.

Based on observations collected at the European Organisation for Astronomical Research in the Southern Hemisphere under ESO programme 106.21VY.001. Original data © ESO, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [ESO's data access policy](https://www.eso.org/cms/eso-data-access-policy.html). Independent reduction, alignment, stacking, false colour and display work by Mind Margins. Reference image credit ESO.
