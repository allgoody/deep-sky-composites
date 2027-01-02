# D204 · NGC 7678 (Hubble)

[Full image · 3432 × 3068](hubble-4-filters.png) · [Spiral detail · 1510 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.151.0/ngc-7678-hubble-layers.zip)

The 3432 × 3068 master covers 2.27′ × 2.03′ at 0.03962″ per pixel. The 1510 × 1250 detail is an exact crop beginning at (961, 909), with (0, 0) at upper left. North is 97.8° left of vertical.

The ESA comparison is reflected horizontally for alignment with the sky grid. The optical gap is displayed using the near-UV and near-infrared measurements, with their geometric mean locally scaled to the measured optical intensities. When the UV is missing the display uses a reduced infrared contribution. F160W also guides optical charge trail suppression, which can affect genuine stellar peaks. Local infrared excess relative to visible light darkens and warms dust lanes for display. Original masks and controls retain the gap.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw2112a/) comes from ESA/Hubble & NASA, A. Riess et al.. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F336W + F555W, F555W + F814W and F814W + F160W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F336W | hst_16874_01_wfc3_uvis_f336w_ies901_drc.fits | 3,204,975 | 3,412 | 267,995 |
| F555W | hst_15640_49_wfc3_uvis_f555w_idxb49_drc.fits | 104,464 | 268 | 2,055 |
| F814W | hst_15640_47_wfc3_uvis_f814w_idxb47_drc.fits | 104,102 | 247 | 4,887 |
| F160W | hst_15640_48_wfc3_ir_f160w_idxb48_drz.fits | 15,454 | 2 | 0 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
