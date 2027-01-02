# D389 · NGC 6760 (Hubble)

[Full image · 2170 × 2180](hubble-3-filters.png) · [Cluster stars · 1041 × 1046](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.182.0/ngc-6760-hubble-layers.zip)

The 2170 × 2180 master covers 1.81′ × 1.82′ at 0.05″ per pixel. The 1041 × 1046 detail is an exact crop beginning at (564, 567), with (0, 0) at upper left. North is 0° left of vertical.

The field uses near ultraviolet, broad optical and narrow H-alpha exposures. The F625W exposure contributes to all three channels. Bright stars retain diffraction spikes and occasional saturation.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=287.80025+1.0304722&fov=0.06222222222222223&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W + F625W, F625W and F658N + F625W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_12746_01_wfc3_uvis_f336w_ibw701_drc.fits | 0 | 3,787 | 0 |
| F625W | hst_12746_02_acs_wfc_f625w_jbw702_drc.fits | 0 | 328 | 0 |
| F658N | hst_12746_02_acs_wfc_f658n_jbw702_drc.fits | 0 | 1,470 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
