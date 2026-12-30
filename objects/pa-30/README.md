# Pa 30 · DS-467 · Version 3

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [pa-30-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.102.0/pa-30-chandra-layers.zip) (108 MB). 8 grayscale layers, 10 masks, measured-only control, source checksums and processing notes. Includes a [3,150 × 2,800 px Gemini optical view with J-band core support](auxiliary/gemini-optical.png).

**3150 × 2800 px** each, RGB16. North is up and east is left. The field spans 255.15 × 226.8 arcsec at the Gemini stack sampling of 0.081 arcsec per pixel. The initial grid is 3880 × 3600 with a zero-based crop origin of (390, 375). The other instruments have coarser native resolution. This display combines different epochs and point-spread functions, so the hues and intensities are qualitative.

- `chandra-multi.png` combines [S II] green filaments, optical stars, a cyan central Chandra source, violet XMM-Newton emission and the pink and amber WISE shell.
- `gemini-optical.png` isolates the optical [S II] structure in copper with pale blue-white stellar light. [O III] helps identify the stellar continuum. Pan-STARRS and J brightness also influence stellar colour separation. The J layer supplies bright-star support, including the saturated centre. X-ray and shell infrared layers are omitted.

## Observations

The Gemini contribution uses public Gemini North GMOS DRAGONS reduced science stacks from [GN-2025A-FT-112](https://archive.gemini.edu/searchform/GN-2025A-FT-112), PI T. Cunningham. The [study](https://doi.org/10.3847/1538-4357/ae9cb2) describes the observations. Based on observations obtained at the international Gemini Observatory, a program of NSF NOIRLab, managed by AURA under cooperative agreement with the NSF on behalf of the Gemini partnership of the United States, Canada, Chile, Brazil, Argentina and Korea.

| Gemini stack stem | Band | Exposures | Position angle |
|---|---|---|---|
| N20250726S0103 | [S II] | 10 × 500 s | 10° |
| N20250727S0115 | [S II] | 3 × 500 s | 10° |
| N20250801S0096 | [S II] | 5 × 100 s | 42° |
| N20250728S0054 | [O III] | 5 × 500 s | 10° |
| N20250801S0094 | [O III] | 2 × 500 s | 10° |
| N20250805S0104 | [O III] | 6 × 500 s | 42° |

Those exposures total 7000 s and 6500 s respectively before rejection and edge losses. Stack brightness is normalized empirically against unsaturated stars. Exposure totals are not multiplicative photometric factors. Full file names, hashes, WCS and data-quality counts appear in `processing.json`.

Version 2 supplies registered display layers from NASA/CXC Chandra ACIS-I ObsID 23419, ESA XMM-Newton EPIC, NASA/JPL-Caltech AllWISE W3/W4 with Lang unWISE coadd detail, Pan-STARRS DR1 r and 2MASS J via CDS HiPS. The v2 recipe and records document those inputs, exposure estimates and exclusions. These layers are resampled via common tangent coordinates. No pixels from either published comparison enter the displays.

## Rendering and checks

The Gemini projection uses finite SCI values with DQ zero, bilinear sampling with at least 99% valid interpolation weight, and a residual offset from matched stellar centroids. Median residuals span 0.31 to 1.55 pixels across five matches of 137–299 stars each. Both bands use local clipped sky removal. [S II] uses the first night with 23% second-night response in consistent overlap. Bright outliers fall back to the second night. The short exposure covers 1922 additional pixels and reduces excess diffraction light where a different orientation measures less. [O III] uses the three-stack median, with a guarded two-stack average where needed.

The narrow filaments come from [S II] measurements enhanced with isotropic contrast differences, without radial filters or drawn structure. A local signal gate limits faint background colour. Continuum and bright stellar regions receive less line colour. A faint diffraction wing from the bright off-frame star remains near the lower-left edge. Weak horizontal rays remain near bright stars. Individual points can still include residual noise, continuum colour or saturation. The [O III] data chiefly support stars. No separate identification of oxygen filaments is implied.

White masks flag the named condition. The [S II] and [O III] unsupported counts are 337 and 156. All 156 pixels missing both bands coincide with a single bright star and fall within the 13,009-pixel J-core mask. J photometry supplies core light. `J-core.png` marks every stronger J contribution. Saturated optical flux cannot be recovered quantitatively. The measured-only RGB control shows [S II] in red, the mean of both stretches in green and [O III] in blue after stack combination but before display enhancement, black wherever either measurement is unavailable. The ACIS geometric exposure image is separate. Eight positive monochrome display layers have scales in `processing.json`. See `image-dimensions.csv` for all image sizes.

## Comparison credits

The [2024 CXC reference](https://chandra.harvard.edu/photo/2024/snr1181/) uses different imaging and framing. Credit NASA/CXC/U. Manitoba/C. Treyturik, ESA/C. Treyturik, Pan-STARRS, NOIRLab/MDM/Dartmouth/R. Fesen, NASA/JPL/Caltech. Processing by Univ. of Manitoba/Gilles Ferrand and Jayanne English.

The [NOIRLab optical comparison](https://noirlab.edu/public/images/noirlab2624a/) is reduced and rotated 180° for approximate orientation, with a different roll and field. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit International Gemini Observatory/NOIRLab/NSF/AURA. PI T. Cunningham (Center for Astrophysics — Harvard & Smithsonian). Processing J. Miller and M. Rodriguez (International Gemini Observatory/NSF NOIRLab), T.A. Rector (University of Alaska Anchorage/NSF NOIRLab), D. de Martin and M. Zamani (NSF NOIRLab).

## Reproduction

Restore the v2 inputs and the six `_reducedStack.fits` files and ledger in `objects/pa-30/chandra/src-images/gemini`. For the optional second comparison restore `noirlab2624a.jpg` and `noirlab2624a-source.json` in `out/week4-batch16/upper467`. Run from the lab root with the shared ACIS geometry module available.

    python.exe -I tools/combine_week4_467_v2.py --prepare --force --export
    python.exe -I tools/combine_week4_467_v3.py --prepare --force --export
