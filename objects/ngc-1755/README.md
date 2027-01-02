# D413 · NGC 1755 (Hubble)

[Full image · 1860 × 1952](hubble-3-filters.png) · [Cluster stars · 892 × 936](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.186.0/ngc-1755-hubble-layers.zip)

The 1860 × 1952 master covers 1.55′ × 1.63′ at 0.05″ per pixel. The 892 × 936 detail is an exact crop beginning at (484, 508), with (0, 0) at upper left. North is 0° left of vertical.

The supplementary F475W exposure is a parallel field with no coverage and is excluded. F336W and F814W guide the region where the F555W detector has no coverage. Bright stars can retain diffraction spikes and charge bleed. Isolated F555W peaks over faint backgrounds are reduced if there is no corresponding signal in the other two filters. Faint points may be attenuated.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=73.8119583+-68.2040556&fov=0.06222222222222223&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W, F555W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_14204_05_wfc3_uvis_f336w_icu805_drc.fits | 23 | 1,999 | 0 |
| F555W | hst_9891_50_acs_wfc_f555w_j8ne50_drc.fits | 114,513 | 2,261 | 0 |
| F814W | hst_14204_05_wfc3_uvis_f814w_icu805_drc.fits | 3 | 1,858 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
