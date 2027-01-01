# D082 · NGC 5905 (Hubble)

[Full image · 3650 × 1960](hubble-3-filters.png) · [Inner spiral · 1510 × 1300](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.131.0/ngc-5905-hubble-layers.zip)

The 3650 × 1960 master covers 2.41′ × 1.29′ at 0.03962″ per pixel. The 1510 × 1300 detail is an exact crop beginning at (1090, 320), with (0, 0) at upper left. North is 46.4° right of vertical.

Rotated to keep the galaxy core and the longer arm segments on the same detector, outside the common WFC3 chip gap. The outer arms extend beyond this field. The short ultraviolet channel is smoothed more strongly in faint areas. Isolated stars, diffraction spikes and small detector marks remain.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=228.8471667+55.5173611&fov=0.06112499999999999&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F225W + F438W, F438W + F625W and F625W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F225W | hst_18081_01_wfc3_uvis_f225w_ifo001_drc.fits | 0 | 2 | 658 |
| F438W | hst_18081_01_wfc3_uvis_f438w_ifo001_drc.fits | 6 | 2,024 | 70,768 |
| F625W | hst_18081_01_wfc3_uvis_f625w_ifo001_drc.fits | 0 | 1,240 | 8,799 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
