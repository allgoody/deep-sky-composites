# D382 · NGC 4861 (Hubble + Legacy)

[Full image · 3196 × 3116](hubble-legacy-7-filters.png) · [Bright knots · 1510 × 1250](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.181.0/ngc-4861-hubble-layers.zip)

The 3196 × 3116 master covers 2.11′ × 2.06′ at 0.03962″ per pixel. The 1510 × 1250 detail is an exact crop beginning at (843, 933), with (0, 0) at upper left. North is 0° left of vertical.

Ground-based optical g and z measurements guide colour and continuity across the common Hubble detector gap. Resolution varies across the disk. Red includes H-alpha and sulfur line measurements. Blue and green include oxygen emission. Legacy Surveys / D. Lang (Perimeter Institute), https://www.legacysurvey.org/acknowledgment/ and https://creativecommons.org/licenses/by/4.0/ . At low surface brightness the display favours the broad-band continuum over the narrow-band channels. Bright knots receive stronger Hubble weighting. A narrow vertical dropout in the z-band cutout is tapered into the measured g continuum. The original z-band data remain in the band layer.

## Sources and interpretation

The registered measurements come from Legacy Surveys DR10 / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=194.75975+34.8594444&fov=0.050833333333333335&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F487N + F502N + g + g, F502N + F814W + g + z and F658N + F673N + F814W + z. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F487N | hst_12497_02_wfc3_uvis_f487n_ibse02_drc.fits | 106,470 | 611 | 4,982 |
| F502N | hst_12497_02_wfc3_uvis_f502n_ibse02_drc.fits | 105,933 | 397 | 981 |
| F658N | hst_12497_02_wfc3_uvis_f658n_ibse02_drc.fits | 106,433 | 687 | 3,093 |
| F673N | hst_12497_02_wfc3_uvis_f673n_ibse02_drc.fits | 99,867 | 747 | 8,444 |
| F814W | hst_12497_02_wfc3_uvis_f814w_ibse02_drc.fits | 106,442 | 239 | 5,633 |
| g | g.fits | 0 | 0 | 0 |
| z | z.fits | 675 | 0 | 0 |



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
