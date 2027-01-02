# D160 · NGC 1427A (Hubble)

[Full image · 3364 × 3420](hubble-4-filters.png) · [Star formation · 1620 × 1330](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.144.0/ngc-1427a-hubble-layers.zip)

The 3364 × 3420 master covers 2.80′ × 2.85′ at 0.05″ per pixel. The 1620 × 1330 detail is an exact crop beginning at (965, 550), with (0, 0) at upper left. North is 115° left of vertical.

NGC 1427A is shown in four ACS bands, with F660N added to the red component to show emission knots. Registration uses common features in F475W and the other filters. The narrow-band frame has a larger fitted shift than the continuum frames. Individual channel limits suppress background noise. Residual grain remains in the faint outer disk.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/opo0509a/) comes from NASA , ESA , and The Hubble Heritage Team STScI / AURA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F475W, F625W and F660N + F775W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F475W | hst_9689_01_acs_wfc_f475w_j8kk01_drc.fits | 0 | 11 | 7,257 |
| F625W | hst_9689_01_acs_wfc_f625w_j8kk01_drc.fits | 0 | 29 | 10,775 |
| F660N | hst_9689_01_acs_wfc_f660n_j8kk01_drc.fits | 0 | 64 | 636,899 |
| F775W | hst_9689_01_acs_wfc_f775w_j8kk01_drc.fits | 0 | 69 | 23,217 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
