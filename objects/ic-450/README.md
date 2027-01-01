# D066 · IC 450 (Hubble)

[Full image · 1410 × 1500](hubble-4-filters.png) · [Nucleus · 940 × 840](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.128.0/ic-450-hubble-layers.zip)

The 1410 × 1500 master covers 0.93′ × 0.99′ at 0.03962″ per pixel. The 940 × 840 detail is an exact crop beginning at (180, 215), with (0, 0) at upper left. North is 33.5° left of vertical.

The narrow red channel includes continuum light and any in-band line emission. The comparison samples broader optical filters. The separate ACS F814W observation supplies deep broadband signal. The sampling is adjusted by about ten optical pixels to register the galaxy and surrounding compact objects. A foreground star can be displaced by several more pixels across observing epochs. Some compact sources and the central diffraction pattern remain prominent. The comparison has an anomalous dark point at the nucleus rather than a reliable measurement of core brightness. Single-filter masks also flag supported positions where a high excursion relative to the broadband guide was replaced with the guide signal in the display only. Real high-contrast emission in an individual channel may be reduced.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=103.0510417+74.4270833&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F547M, F621M and F680N + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F547M | hst_12365_05_wfc3_uvis_f547m_ibly05_drc.fits | 0 | 1,297 | 43,120 |
| F621M | hst_12365_05_wfc3_uvis_f621m_ibly05_drc.fits | 0 | 4,828 | 28,900 |
| F680N | hst_12365_05_wfc3_uvis_f680n_ibly05_drc.fits | 0 | 7,864 | 47,023 |
| F814W | hst_15444_57_acs_wfc_f814w_jdrw57_drc.fits | 0 | 50 | 597 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
