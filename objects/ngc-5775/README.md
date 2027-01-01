# D132 · NGC 5775 (Hubble + Webb)

[Full image · 2620 × 2350](hubble-webb-6-filters.png) · [Dust lane · 1540 × 1520](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.139.0/ngc-5775-hubble-layers.zip)

The 2620 × 2350 master covers 2.18′ × 1.96′ at 0.05″ per pixel. The 1540 × 1520 detail is an exact crop beginning at (355, 336), with (0, 0) at upper left. North is 101° right of vertical.

Hubble optical and emission-line measurements guide brightness and continue the galaxy outside the smaller MIRI field. The mid-infrared contribution fades at the edge of its actual coverage. A slight colour change toward the ends is possible. Cross-instrument registration follows archival sky coordinates. Extended dust and starlight differ, so small displacements should not be interpreted as physical offsets. Diffraction remains at bright stars.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble and NASA/ESA/CSA Webb, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1119a/) comes from ESA/Hubble & NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F625W, F625W + F560W + F658N and F658N + F770W + F1500W + F1800W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F625W | hst_10416_03_acs_wfc_f625w_j95x03_drc.fits | 0 | 17 | 991 |
| F658N | hst_10416_03_acs_wfc_f658n_j95x03_drc.fits | 0 | 4 | 3,905 |
| F560W | jw05627-o033_t030_miri_f560w_i2d.fits | 463,938 | 9 | 179 |
| F770W | jw05627-o033_t030_miri_f770w_i2d.fits | 464,666 | 10 | 0 |
| F1500W | jw05627-o033_t030_miri_f1500w_i2d.fits | 462,472 | 11 | 0 |
| F1800W | jw05627-o033_t030_miri_f1800w_i2d.fits | 463,800 | 11 | 114 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
