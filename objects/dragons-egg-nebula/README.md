# Dragon’s Egg Nebula

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (eso-vst):** [dragons-egg-nebula-eso-vst-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.60.0/dragons-egg-nebula-eso-vst-layers.zip) (29 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes. Includes a measured-only control. Retain the supplied ESO headers and survey credits under CC BY 4.0.

A blue-white star illuminates two opposing lobes of gas. The object is the nebula around HD 148937, also catalogued as NGC 6164 and NGC 6165. The bright centre is unresolved and saturated in these exposures. Its shape and rays include telescope diffraction and detector effects.

## Archive observations

The VPHAS+ team observed field 1340 with OmegaCAM at the VST, ESO Paranal, programme 177.D-3023(E). The data comprise two 40 s g_SDSS and two 25 s r_SDSS exposures from 3 May 2013, plus two 120 s NB_659 exposures from 9 May 2015. The selected g and r data retain entire relevant compressed detector extensions plus their original primary headers. Each selected detector passed FITS checksum and data-sum verification.

The two NB_659 products in `src-images/full` are complete exposures. The ESO portal served them without a fixed Content-Length. Both contain the primary header and 32 detectors, end exactly at the final padded data boundary, and pass all 33 recorded DATASUM checks. Their delivered lengths differ slightly from catalogue estimates. These deliveries lack a separate CHECKSUM card. Preserve the six verified local sources, their provenance including byte ranges, and the SHA-256 ledgers.

## Processing

A north-up sky grid with 0.2133 arcsecond sampling aligns the six exposures. The crop is 1,907 × 2,248 pixels, covering 6.78 × 7.99 arcminutes. Each filter has measured coverage across the crop. The reduction matches scales and sky levels in overlapping exposures. Alternate detector positions reduce bad columns and internal reflections. Some residual reflections and differences in the background remain, particularly left of the central star.

The g layer contributes blue, r supports the stellar colours and NB_659 emphasises the warm emission. Relative strengths within the bands distinguish violet highlights and orange ridges. Adaptive smoothing, asinh stretches and a soft display shoulder preserve bright structure. The colour is interpretive, unsuitable for flux measurements.

Both offsets show vertical detector bloom around HD 148937. Where the bright streak extends beyond the central 50 pixels above and below the source, short horizontal interpolations within each affected filter reduce its visibility. The correction increases gradually over 48 pixels. The two masks identify 11,394 g samples and 9,167 r samples, with 11,714 distinct positions in their union (0.27%). NB_659 is unchanged. The central saturated core and a short vertical streak remain. The three grayscale layers and the separate colour control preserve the uncorrected data after registration and combination.

Rebuild with `python -I tools/combine_vphas_week2.py 234 --stage --mix --trial --export`. Add `--force` when refreshing previously projected inputs.

## Reference and credits

The comparison uses [ESO eso2407a](https://www.eso.org/public/images/eso2407a/) only for framing and colour review. The crop and locator show the displayed field. Reference credit — ESO/VPHAS+ team. Acknowledgement — CASU.

Based on data obtained from the ESO Science Archive Facility with DOI [10.18727/archive/65](https://doi.org/10.18727/archive/65). See [Drew et al. 2014, MNRAS 440, 2036](https://ui.adsabs.harvard.edu/abs/2014MNRAS.440.2036D).

Mind Margins selected, registered, cropped, stretched and colour-combined the survey data and reduced detector bloom. Preserve the ESO attribution, [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) and supplied `ESO-headers.txt` with the observations.
