# D286 · NGC 1987 (Hubble)

[Full image · 1746 × 2204](hubble-3-filters.png) · [Cluster stars · 940 × 898](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.165.0/ngc-1987-hubble-layers.zip)

The 1746 × 2204 master covers 1.46′ × 1.84′ at 0.05″ per pixel. The 940 × 898 detail is an exact crop beginning at (603, 478), with (0, 0) at upper left. North is 0° left of vertical.

This field shows the central region within the available detector footprint. Stellar colours combine measurements in the listed filters. Bright stars can retain diffraction spikes and charge bleed. A three-filter optical view shows the cluster and western field. Bright stars retain diffraction spikes and occasional charge bleed.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=81.8214583+-70.7373611&fov=0.06222222222222223&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F435W, F555W and F814W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F435W | hst_10595_04_acs_wfc_f435w_j9es04_drc.fits | 0 | 250 | 0 |
| F555W | hst_10595_04_acs_wfc_f555w_j9es04_drc.fits | 0 | 147 | 0 |
| F814W | hst_10595_04_acs_wfc_f814w_j9es04_drc.fits | 0 | 167 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
