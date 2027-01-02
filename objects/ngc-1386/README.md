# D233 · NGC 1386 (Hubble + Legacy)

[Full image · 1820 × 2818](hubble-legacy-5-filters.png) · [Inner disk · 1140 × 1130](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.156.0/ngc-1386-hubble-layers.zip)

The 1820 × 2818 master covers 1.20′ × 1.86′ at 0.03962″ per pixel. The 1140 × 1130 detail is an exact crop beginning at (344, 822), with (0, 0) at upper left. North is 0° left of vertical.

The three narrow Hubble filters bring out the central structure. Optical g and z from Legacy Surveys provide a smoother stellar continuum at lower resolution. F673N and F487N guide the display near the nucleus, where the survey z band is saturated. Median filtering suppresses some single-band particle hits and can attenuate genuine points. Residual speckles may remain.

## Sources and interpretation

The registered measurements come from Legacy Surveys DR10 / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=54.1924167+-35.9994167&fov=0.050833333333333335&survey=CDS%2FP%2FDES-DR2%2Fcolor) comes from Dark Energy Survey DR2 via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F487N + g, F645N + g + z and F673N + z. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F487N | hst_15350_01_wfc3_uvis_f487n_idlx01_drc.fits | 13,613 | 1,229 | 358,779 |
| F645N | hst_15350_01_wfc3_uvis_f645n_idlx01_drc.fits | 13,653 | 676 | 1,057,361 |
| F673N | hst_15350_01_wfc3_uvis_f673n_idlx01_drc.fits | 13,652 | 2,126 | 59,864 |
| g | g.fits | 0 | 0 | 0 |
| z | z.fits | 0 | 11 | 0 |



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
