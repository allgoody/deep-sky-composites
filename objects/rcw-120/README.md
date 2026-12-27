# RCW 120

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (eso-vst):** [rcw-120-eso-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.60.0/rcw-120-eso-vst-layers.zip) (20 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums and processing notes. Retain the supplied ESO headers and survey credits under CC BY 4.0.

The warmer optical emission fills the bubble. Red submillimetre light picks out clumps along its rim, especially to the south. The image combines the two views in [ESO eso0735b](https://www.eso.org/public/images/eso0735b/) using independent survey observations. The published comparison shows a Schmidt R-band image and an APEX LABOCA map in separate panels. It supplied no pixels to the reconstruction. Reference credit — ESO.

## Observations

The VST Photometric Hα Survey of the Southern Galactic Plane and Bulge (VPHAS+) supplied seven OmegaCAM exposures of field 1059, programme 177.D-3023(C). Three narrowband NB_659 exposures of 120 s and two r_SDSS exposures of 25 s date from 21 July 2012. Two more 25 s r_SDSS exposures from 14 September 2012 extend the common footprint.

The APEX LABOCA ATLASGAL 870 µm map is GAL-m10.5, ESO archive ID ADP.2016-01-20T15:35:06.470, made from 2007–2009 observations. This calibrated Jy/beam map has six-arcsecond sampling and an 18.22-arcsecond beam. Interpret the red emission as broad structure. Its smaller displayed pixels do not imply optical resolution.

## Coverage and colour

The VST data use complete compressed detector extensions selected from each archive exposure, plus their unmodified primary headers. The two sets from ADP.2015-05-11T10:20:38.840 contain separate upper and lower detector selections. The primary header is retained in each. The `src-images` and `supplement` ledgers identify exact inclusive byte ranges and SHA-256 values. Each optical extension passed FITS checksum and data-sum verification. The submillimetre product is complete. Keep the nine local files and their provenance together.

The script registers each detector by its celestial coordinates on a north-up 0.2133 arcsecond grid. Overlapping sky determines brightness offsets. Weights taper over 180 pixels near detector edges. Additional pointings supply measured light from the same filter at detector intersections. The final crop has positive support in every band. Two-by-two averaging gives 3,114 × 3,060 display pixels, spanning 22.14 × 21.76 arcminutes. Small background changes, bright-star saturation, optical reflections and residual detector patterns can remain.

After a low-frequency sky correction and independent asinh stretches, r supplies most of the stellar light. NB_659 gives the gas a golden hue and the 870 µm map adds red. The optical filters overlap in wavelength. This display colour mix does not isolate a pure emission line or measure dust temperature.

Rebuild in the workshop with `python -I tools/combine_vphas_week2.py 192 --stage --apex --mix --patch --trial --export`. When reusing a work directory, add `--force` to refresh cached projections.

## Credits and reuse

Based on data obtained from the ESO Science Archive Facility with DOIs [10.18727/archive/65](https://doi.org/10.18727/archive/65) and [10.18727/archive/20](https://doi.org/10.18727/archive/20).

The VPHAS+ team observed with the VST at ESO Paranal. Credit J. E. Drew and the VPHAS+ team, with acknowledgement to CASU. See [Drew et al. 2014, MNRAS 440, 2036](https://ui.adsabs.harvard.edu/abs/2014MNRAS.440.2036D). ATLASGAL used the APEX telescope in Chile, a collaboration of MPIfR, ESO and OSO. See [Schuller et al. 2009, A&A 504, 415](https://ui.adsabs.harvard.edu/abs/2009A%26A...504..415S).

Mind Margins selected the detector ranges and registered, cropped, stretched and combined the survey data. Retain the ESO attribution, [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) and supplied `ESO-headers.txt` with the data.
