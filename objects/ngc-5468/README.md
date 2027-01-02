# D293 · NGC 5468 (Hubble + Legacy)

[Full image · 2948 × 2968](hubble-legacy-7-filters.png) · [Inner spiral · 1415 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.166.0/ngc-5468-hubble-layers.zip)

The 2948 × 2968 master covers 1.95′ × 1.96′ at 0.03962″ per pixel. The 1415 × 1250 detail is an exact crop beginning at (766, 859), with (0, 0) at upper left. North is 115° right of vertical.

Ground-based optical g and z measurements guide colour and continuity across Hubble detector boundaries. Resolution varies across the disk, especially near the nucleus where several detector gaps cross. Legacy Surveys / D. Lang (Perimeter Institute), https://www.legacysurvey.org/acknowledgment/ and https://creativecommons.org/licenses/by/4.0/ .

## Sources and interpretation

The registered measurements come from Legacy Surveys DR10 / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esawebb.org/images/weic2408a/) comes from NASA, ESA, CSA, STScI, A. Riess (JHU/STScI). It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W + g + F555W, F555W + F625W + g + z and F814W + z + F625W. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_16287_ce_wfc3_uvis_f275w_iebjce_drc.fits | 148,580 | 142 | 273,266 |
| F336W | hst_17194_18_wfc3_uvis_f336w_iey918_drc.fits | 311,075 | 2,050 | 49,720 |
| F555W | hst_15145_5a_wfc3_uvis_f555w_idgg5a_drc.fits | 149,668 | 2,158 | 1,531 |
| F625W | hst_17194_18_wfc3_uvis_f625w_iey918_drc.fits | 311,026 | 1,526 | 1,546 |
| F814W | hst_15145_5a_wfc3_uvis_f814w_idgg5a_drc.fits | 149,762 | 2,792 | 2,725 |
| g | g.fits | 0 | 0 | 0 |
| z | z.fits | 0 | 0 | 0 |



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
