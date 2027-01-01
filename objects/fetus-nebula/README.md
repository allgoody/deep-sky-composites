# NGC 7008 · Fetus Nebula · DS-144

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (panstarrs):** [fetus-nebula-panstarrs-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.63.0/fetus-nebula-panstarrs-layers.zip) (6 MB). Each grayscale layer shows one stretched filter on the master image grid. Includes source identifiers, checksums, masks and processing notes.

The 696 × 696 px RGB16 view covers 174 arcseconds on a side at the original 0.25 arcseconds per pixel. North is up and east is left. The five Pan-STARRS1 3π survey stacks show the complete main shell. The earlier, separate Hubble images cover only part of the northern rim (WFPC2) and the central stars (WFC3).

## Signal and colour

The original PS1 g, r, i, z and y products come from [STScI](https://ps1images.stsci.edu/cgi-bin/ps1filenames.py?ra=315.1366666667&dec=54.54305555556&filters=grizy&type=stack), skycell 2397.063. The source ledger gives the five direct archive URLs, sizes and SHA-256 values. The code reads the original science plane, reverses the PS1 asinh scaling with BOFFSET and BSOFTEN, divides by EXPTIME and removes the median sky in two edge strips. Across 56 stars the median positional differences between r and each other band are 0.10 to 0.13 px. All five images share one grid. No interpolation for registration is needed.

An asinh stretch with local contrast over a 14 px radius in the display brings out the central dark regions and arcs. The colour uses g and r relative strength to separate cyan and rose emission. The i, z and y measurements help distinguish starlight and set warmer stellar colours. These broadband data do not isolate specific emission lines or measure dust properties. The five individual grayscale layers show sky-subtracted and stretched measurements without the display corrections.

## Coverage and limitations

Of 484,416 output positions, 482,068 have all five bands, 2,348 lack at least one band and 696 lack all five. The brightest foreground stars are saturated. Their cores are presented as neutral white limits, with no inferred stellar detail. Isolated losses elsewhere are softened using nearby measurements. White in the five filter masks denotes measured support. White in saturation.png marks the 1,847 positions treated as saturated. The interpolated.png mask outlines the broader area considered for blending in and around missing samples. The bleed.png mask outlines the area above the brighter star where the r-only excess was limited using g, i and z.

The stacks also contain thin diagonal dark streaks in different directions in g and r. The primary uses a 0.7–1.2 px noise filter with a same-band morphological closing to moderate narrow deficits in faint regions. This softens some fine structure. Residual streaks, stellar halos and uneven sky near the lower rim remain possible. The measured-only.png control skips the deficit correction, bleed suppression and missing-sample treatment. It blacks out all positions lacking any of the five bands. Neither view is suitable for photometry.

## Sources and context

The [Kitt Peak image](https://noirlab.edu/public/images/noao-n7008starkey/) by KPNO/NOIRLab/NSF/AURA/Donn and Aaron Starkey/Adam Block appears only as a comparison and locator. The matched crop uses 69 stars to register the published image to the PS1 field. The independent Hubble details and their ledgers retain the original dates and separate processing.

Pan-STARRS1 Surveys and public science archive credit the Institute for Astronomy, University of Hawaiʻi, Pan-STARRS Project Office, Max Planck Society and its institutes for astronomy and extraterrestrial physics, Johns Hopkins University, Durham University, University of Edinburgh, Queen’s University Belfast, Harvard-Smithsonian Center for Astrophysics, Las Cumbres Observatory Global Telescope Network, National Central University of Taiwan, STScI, NASA (NNX08AR22G), NSF (AST-1238877), University of Maryland, Eötvös Loránd University and Los Alamos National Laboratory. See [Pan-STARRS1 archive](https://archive.stsci.edu/panstarrs/).

Rebuild from the workshop root with the five verified inventory inputs present.

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week2_144.py --export

## Licence of this image

**The terms of one source are not stated.** No licence was found for the Pan-STARRS1 data. STScI asks for the [survey acknowledgement](https://archive.stsci.edu/publishing/mission-acknowledgements). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle the terms of that source, so check with the provider before commercial use.

Keep this credit:

> Pan-STARRS1 Surveys, from MAST/STScI. Processing: Mind Margins.
