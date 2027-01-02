# D198 · NGC 3358 (Hubble)

[Full image · 3002 × 2646](hubble-4-filters.png) · [Nucleus · 1440 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.150.0/ngc-3358-hubble-layers.zip)

The 3002 × 2646 master covers 1.98′ × 1.75′ at 0.03962″ per pixel. The 1440 × 1250 detail is an exact crop beginning at (781, 698), with (0, 0) at upper left. North is 0° left of vertical.

The Hubble comparison crosses an optical detector gap. Here infrared measurements carry the display across that gap, with the F665N and F625W substitutes scaled by 0.32 and 0.68 respectively. Narrowband particle trails are attenuated with F625W as a guide. Genuine compact emission peaks can also be attenuated. Resolution and colour vary near coverage transitions.

## Sources and interpretation

The registered measurements come from NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=160.8875833+-36.4106944&fov=0.050833333333333335&survey=CDS%2FP%2FHST%2Fcolor) comes from NASA/ESA Hubble, STScI via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F625W, F625W + F110W and F665N + F110W + F130N. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F625W | hst_14095_89_wfc3_uvis_f625w_icvz89_drc.fits | 126,292 | 12,576 | 108,387 |
| F665N | hst_14095_89_wfc3_uvis_f665n_icvz89_drc.fits | 125,932 | 23,738 | 254,230 |
| F110W | hst_14095_89_wfc3_ir_f110w_icvz89_drz.fits | 134,872 | 0 | 0 |
| F130N | hst_14095_89_wfc3_ir_f130n_icvz89_drz.fits | 201,311 | 0 | 250 |

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
