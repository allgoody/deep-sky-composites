# D300 · NGC 3810 (Hubble + Legacy)

[Full image · 1500 × 1100](hubble-legacy-6-filters.png) · [Spiral arms · 720 × 528](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.167.0/ngc-3810-hubble-layers.zip)

The 1500 × 1100 master covers 1.60′ × 1.18′ at 0.06415″ per pixel. The 720 × 528 detail is an exact crop beginning at (390, 286), with (0, 0) at upper left. North is 66.1° left of vertical.

The 0.064 arcsec grid resolves optical detail from UVIS. Infrared colours are coarser. Where the optical detector gap crosses the field, coarser Legacy g and z measurements guide continuity. Legacy Surveys / D. Lang (Perimeter Institute), https://www.legacysurvey.org/acknowledgment/ and https://creativecommons.org/licenses/by/4.0/ .

## Sources and interpretation

The registered measurements come from Legacy Surveys DR10 / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://esahubble.org/images/potw1006a/) comes from ESA/Hubble and NASA. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are g + F555W, F555W + z + F105W and F125W + F160W + z. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F555W | hst_17128_97_wfc3_uvis_f555w_if1z97_drc.fits | 31,187 | 410 | 688,195 |
| F105W | hst_17128_97_wfc3_ir_f105w_if1z97_drz.fits | 0 | 0 | 0 |
| F125W | hst_17128_97_wfc3_ir_f125w_if1z97_drz.fits | 0 | 0 | 0 |
| F160W | hst_17128_97_wfc3_ir_f160w_if1z97_drz.fits | 0 | 0 | 0 |
| g | g.fits | 0 | 0 | 0 |
| z | z.fits | 0 | 0 | 0 |



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
