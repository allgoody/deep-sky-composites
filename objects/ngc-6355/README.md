# D046 · NGC 6355 (Hubble)

[Full image · 3740 × 2212](hubble-3-filters.png) · [Cluster core · 1400 × 1160](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.125.0/ngc-6355-hubble-layers.zip)

The 3740 × 2212 master covers 3.12′ × 1.84′ at 0.05″ per pixel. The 1400 × 1160 detail is an exact crop beginning at (1180, 496), with (0, 0) at upper left. North is 32.1° left of vertical.

The central field of this crowded globular cluster combines ACS optical imaging and WFC3 blue imaging. The blue contribution tapers toward its detector boundary. F606W guides the blue display outside the F438W footprint. Registration of the blue and long-wave images was refined against F606W at the subpixel level using high-pass structure around the centre. Point-source colours are sensitive to crowding and small position differences between observing epochs. The brightest diffraction spikes and star cores remain visible.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2301a/) comes from ESA/Hubble & NASA, E. Noyola, R. Cohen. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F438W, F606W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F438W | hst_11628_06_wfc3_uvis_f438w_ib2y06_drc.fits | 1,758,867 | 2,131 | 0 |
| F606W | hst_15065_07_acs_wfc_f606w_jdig07_drc.fits | 0 | 68 | 0 |
| F814W | hst_15065_08_acs_wfc_f814w_jdig08_drc.fits | 0 | 113 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
