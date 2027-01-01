# D048 · IC 1613 (Hubble)

[Full image · 874 × 972](hubble-3-filters.png) · [Stellar detail · 520 × 490](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.125.0/ic-1613-hubble-layers.zip)

The 874 × 972 master covers 1.87′ × 2.08′ at 0.1283″ per pixel. The 520 × 490 detail is an exact crop beginning at (185, 190), with (0, 0) at upper left. North is 17.3° right of vertical.

The field projects onto IC 1613. Three WFC3 near-infrared medium-band exposures from proposal 16162 resolve stars in a crowded field with background galaxies. The central elliptical source need not be physically associated with IC 1613. The wavelength range is narrow, and colour contrast is amplified to separate subtle differences between filters. Two optical ACS images from GO 15275 were checked as potential supplements. Their actual WCS places the observed parallel field outside this sky area and both were excluded. The Pan-STARRS1 comparison records optical light at lower resolution.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=16.199125+2.1177778&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F127M, F139M and F153M. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F127M | hst_16162_18_wfc3_ir_f127m_ied318_drz.fits | 0 | 343 | 0 |
| F139M | hst_16162_18_wfc3_ir_f139m_ied318_drz.fits | 0 | 407 | 0 |
| F153M | hst_16162_18_wfc3_ir_f153m_ied318_drz.fits | 0 | 290 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
