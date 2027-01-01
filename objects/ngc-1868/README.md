# D124 · NGC 1868 (Hubble)

[Full image · 2370 × 2260](hubble-3-filters.png) · [Cluster detail · 1320 × 1280](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.138.0/ngc-1868-hubble-layers.zip)

The 2370 × 2260 master covers 1.56′ × 1.49′ at 0.03962″ per pixel. The 1320 × 1280 detail is an exact crop beginning at (492, 485), with (0, 0) at upper left. North is 0° left of vertical.

F336W and F814W define the stellar colour gradient, with narrow red F656N combined at longer wavelengths. The display limits high narrowband peaks without corroborating broadband structure. F656N-peak.png marks the changes, which may affect real compact emission. Crowding, diffraction and saturation limit bright stellar colours. The Hubble comparison may share observations and shows a blue diagonal detector artifact at upper left.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=78.65125+-63.9545&fov=0.06112499999999999&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W, F336W + F814W and F814W + F656N. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_14710_07_wfc3_uvis_f336w_id6i07_drc.fits | 0 | 113 | 0 |
| F656N | hst_14710_07_wfc3_uvis_f656n_id6i07_drc.fits | 2 | 2,728 | 0 |
| F814W | hst_14710_07_wfc3_uvis_f814w_id6i07_drc.fits | 6 | 526 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
