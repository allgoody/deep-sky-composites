# D288 · NGC 4507 (Hubble + Legacy)

[Full image · 1198 × 1656](hubble-legacy-6-filters.png) · [Nucleus · 575 × 794](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.165.0/ngc-4507-hubble-layers.zip)

The 1198 × 1656 master covers 0.79′ × 1.09′ at 0.03962″ per pixel. The 575 × 794 detail is an exact crop beginning at (311, 431), with (0, 0) at upper left. North is 0° left of vertical.

The WFC3 narrow and medium bands contain bright particle tracks. A robust four-filter median is used in the display for flagged positive excursions, which can suppress genuine emission features. The unmodified layers and flags remain available. Legacy Surveys DR10 g and z supply broad optical colour. Legacy Surveys / D. Lang (Perimeter Institute), https://www.legacysurvey.org/acknowledgment/ and https://creativecommons.org/licenses/by/4.0/ . Survey colour tapers toward the bright nucleus to avoid saturation. Some particle traces may remain.

## Sources and interpretation

The registered measurements come from Legacy Surveys DR10 / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=188.902625+-39.90925&fov=0.06112499999999999&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F547M + g, F621M + F665N and F673N + z. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F547M | hst_12365_03_wfc3_uvis_f547m_ibly03_drc.fits | 0 | 5,413 | 13,462 |
| F621M | hst_12365_03_wfc3_uvis_f621m_ibly03_drc.fits | 0 | 4,987 | 12,423 |
| F665N | hst_12365_03_wfc3_uvis_f665n_ibly03_drc.fits | 0 | 135 | 123,151 |
| F673N | hst_12365_03_wfc3_uvis_f673n_ibly03_drc.fits | 0 | 7,372 | 17,279 |
| g | g.fits | 0 | 0 | 0 |
| z | z.fits | 0 | 2 | 0 |



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
