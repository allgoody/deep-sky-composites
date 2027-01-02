# D215 · NGC 6522 (Hubble)

[Full image · 1638 × 1912](hubble-5-filters.png) · [Central stars · 1104 × 1080](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.153.0/ngc-6522-hubble-layers.zip)

The 1638 × 1912 master covers 1.36′ × 1.59′ at 0.05″ per pixel. The 1104 × 1080 detail is an exact crop beginning at (253, 423), with (0, 0) at upper left. North is 0° left of vertical.

This portrait view retains the central cluster while avoiding the intersection of detector gaps. Narrowband F658N guides optical bleed reduction, which can soften some stars. The display tapers incomplete bands at detector edges. The reference crosses survey tiles with differing colours.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=270.8919583+-30.0339722&fov=0.06222222222222223&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F435W + F555W, F625W and F658N + F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F435W | hst_9690_e1_acs_wfc_f435w_j8kce1_drc.fits | 61,574 | 718 | 0 |
| F555W | hst_15232_07_wfc3_uvis_f555w_idla07_drc.fits | 243,341 | 1,121 | 0 |
| F625W | hst_9690_e1_acs_wfc_f625w_j8kce1_drc.fits | 66,232 | 114 | 0 |
| F658N | hst_9690_e1_acs_wfc_f658n_j8kce1_drc.fits | 66,235 | 90 | 0 |
| F814W | hst_15232_07_wfc3_uvis_f814w_idla07_drc.fits | 241,938 | 1,464 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
