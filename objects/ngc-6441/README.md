# D418 · NGC 6441 (Hubble)

[Full image · 2620 × 2552](hubble-5-filters.png) · [Cluster core · 1257 × 1224](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.187.0/ngc-6441-hubble-layers.zip)

The 2620 × 2552 master covers 1.73′ × 1.69′ at 0.03962″ per pixel. The 1257 × 1224 detail is an exact crop beginning at (681, 664), with (0, 0) at upper left. North is 0° left of vertical.

This field shows the central region within the available detector footprint. Stellar colours combine measurements in the listed filters. Bright stars can retain diffraction spikes and charge bleed. The display tapers incomplete bands near detector edges using the available measurements. Resolution and colour can change across these boundaries. Strong F606W or F814W excursions over faint backgrounds in F438W or F336W are attenuated with the brighter normalized alternative. This reduces charge bleed and may attenuate some red stars.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=267.5535+-37.0510833&fov=0.050833333333333335&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W + F438W, F438W + F606W and F606W + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_13297_69_wfc3_uvis_f275w_icau69_drc.fits | 0 | 4,256 | 0 |
| F336W | hst_13297_69_wfc3_uvis_f336w_icau69_drc.fits | 84,653 | 11,523 | 0 |
| F438W | hst_13297_71_wfc3_uvis_f438w_icau71_drc.fits | 84,189 | 5,356 | 0 |
| F606W | hst_10775_51_acs_wfc_f606w_j9l951_drc.fits | 0 | 115 | 0 |
| F814W | hst_10775_51_acs_wfc_f814w_j9l951_drc.fits | 0 | 94 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
