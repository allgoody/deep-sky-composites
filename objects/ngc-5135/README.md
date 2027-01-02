# D371 · NGC 5135 (Hubble)

[Full image · 2940 × 1950](hubble-4-filters.png) · [Inner spiral · 1411 × 936](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.179.0/ngc-5135-hubble-layers.zip)

The 2940 × 1950 master covers 1.94′ × 1.29′ at 0.03962″ per pixel. The 1411 × 936 detail is an exact crop beginning at (764, 507), with (0, 0) at upper left. North is 0° left of vertical.

This field shows the central region within the available detector footprint. Colours depend on the assigned bands and can differ from the reference. The display tapers incomplete bands near detector edges using the available measurements. Resolution and colour can change across these boundaries. F547M has a smaller footprint. The overlapping F438W and F814W bands guide colour near its edges.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=201.4335833+-29.8336667&fov=0.050833333333333335&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W, F438W + F547M and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_16914_04_wfc3_uvis_f336w_ieu004_drc.fits | 0 | 12 | 83,401 |
| F438W | hst_16914_z9_wfc3_uvis_f438w_ieu0z9_drc.fits | 0 | 280 | 3,009 |
| F547M | hst_16246_06_wfc3_uvis_f547m_iebn06_drc.fits | 2,491,449 | 334 | 4,059 |
| F814W | hst_16914_z9_wfc3_uvis_f814w_ieu0z9_drc.fits | 12 | 1,187 | 13,233 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
