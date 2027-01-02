# D274 · NGC 416 (Hubble)

[Full image · 2352 × 2160](hubble-5-filters.png) · [Cluster stars · 1315 × 1128](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.163.0/ngc-416-hubble-layers.zip)

The 2352 × 2160 master covers 1.55′ × 1.43′ at 0.03962″ per pixel. The 1315 × 1128 detail is an exact crop beginning at (488, 508), with (0, 0) at upper left. North is 0° left of vertical.

F555W and F814W guide the blue and ultraviolet bands near detector edges. The display emphasises the warm stellar population. The brightest stars retain diffraction spikes.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=16.99375+-72.3550556&fov=0.050833333333333335&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W + F438W, F438W + F555W and F555W + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_15630_03_wfc3_uvis_f275w_idxz03_drc.fits | 172,879 | 401 | 0 |
| F336W | hst_14069_08_wfc3_uvis_f336w_icz608_drc.fits | 205,666 | 1,177 | 0 |
| F438W | hst_14069_08_wfc3_uvis_f438w_icz608_drc.fits | 206,056 | 58 | 0 |
| F555W | hst_10396_21_acs_wfc_f555w_j96121_drc.fits | 0 | 3 | 0 |
| F814W | hst_10396_21_acs_wfc_f814w_j96121_drc.fits | 0 | 20 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
