# D221 · IC 831 (Hubble + Legacy)

[Full image · 1960 × 1340](hubble-legacy-6-filters.png) · [Nucleus · 960 × 760](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.154.0/ic-831-hubble-layers.zip)

The 1960 × 1340 master covers 1.29′ × 0.88′ at 0.03962″ per pixel. The 960 × 760 detail is an exact crop beginning at (514, 294), with (0, 0) at upper left. North is 0° left of vertical.

The Hubble detector gaps cross on the upper side of IC 831. Coarser Legacy Surveys g and z measurements guide these areas using matched optical scalings and reduced contributions for UV coverage gaps. Hubble optical bands carry the finer detail, with a modest ultraviolet contribution. The F555W offset is based on image registration against F814W. Some isolated points, especially in the UV, may be residual particle hits.

## Sources and interpretation

The registered measurements come from Legacy Surveys DR10 / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and NASA/ESA Hubble, STScI and MAST. The input archive identifiers, file URLs and digests are recorded in the source ledgers. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=193.183625+26.4704167&fov=0.050833333333333335&survey=CDS%2FP%2FPanSTARRS%2FDR1%2Fcolor-z-zg-g) comes from Pan-STARRS1 DR1, STScI and PS1 Consortium via CDS HiPS2FITS. It provides sky context and does not contribute to any composite pixel. A Hubble survey or release may share some of the original data. Differences in epoch, resolution, colour treatment and field boundaries are expected.

The base colour groups from blue to red are F275W + F336W + g, F555W + g and F814W + z. Within a group, normalized band strengths are averaged. The display applies the mixture and intensity transfer specified in design.json, with local contrast, a smooth highlight shoulder and interpretive colour. Each filter uses its own recorded limits or the specified percentiles of a half-rate spatial sample. Optical and infrared channels do not necessarily have equal native resolution. The measured control is a simple asinh mapping. It can saturate at the bright end and stays black outside the common footprint.

## Measurements and masks

Each local WCS transform is approximated by a fitted affine map. The original source pixels must have finite science values and positive finite weights. Single-band Legacy cutouts use finite nonzero pixels instead. Bilinear interpolation uses the supported portion of each footprint and requires a support weight of at least 0.02. A white band mask denotes measurement support. Support does not guarantee unsaturated flux. Where a band is absent the display can borrow a weighted estimate from available channels at that position. The isolated flags mark sharp excursions replaced with a local median in the display only. Discordant flags, when present, mark single-filter peaks against faint backgrounds reduced with a smoothed median. These corrections may attenuate some genuine unresolved points. Layer codes and masks remain independent of these adjustments.

The PNGs for master, detail and measured control use 16-bit RGB. In a valid 16-bit signal layer, the registered value is approximately knee × sinh(asinh_low + (asinh_high − asinh_low) × code/65535). For coefficients, source transformations and output hashes see processing.json. Use the original FITS arrays for photometry.

| Band | Source | Missing | Isolated flags | Discordant flags |
|---|---|---:|---:|---:|
| F275W | hst_14779_04_wfc3_uvis_f275w_id7604_drc.fits | 1,184 | 829 | 7,389 |
| F336W | hst_15166_54_wfc3_uvis_f336w_idi154_drc.fits | 64,000 | 981 | 54,128 |
| F555W | hst_14668_37_wfc3_uvis_f555w_id9637_drc.fits | 47,159 | 618 | 2,947 |
| F814W | hst_15166_54_wfc3_uvis_f814w_idi154_drc.fits | 64,021 | 579 | 4,221 |
| g | g.fits | 0 | 0 | 0 |
| z | z.fits | 0 | 0 | 0 |



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
