# D050 · NGC 3938

[Full image · 1100 × 1100](spitzer-legacy-5-filters.png) · [Infrared dust · 1100 × 1100](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.126.0/ngc-3938-spitzer-layers.zip)

The 1100 × 1100 master and equally sized Spitzer view share a tangent plane centred on ICRS 178.206045°, +44.120722° with 0.37″ sampling and a 30° rotation in its WCS PC matrix. The master uses optical g from the DESI Legacy Imaging Surveys DR10 viewer with all four [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc3938.html) mosaics. The z archive cutout had visible discontinuities across the outer disk and was excluded entirely. The optical band traces the spiral structure and bright knots. A warmer component emphasizes infrared excess. The supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in gold. The control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB.

IRAC uses the common 0.75″ projected mosaic scale and tangent point, individual reference pixels and positive coverage maps. The residual SIP terms were omitted on those grids. Legacy g comes from the g-band input listed in sources.csv. All five bands have complete coverage across the final view. Phase correlation gave a residual shift between g and IRAC1 of about 0.2″, smaller than the IRAC sampling. Asinh compression and local contrast emphasize the dust lanes and outer arms.

The registration check used the SINGS archival optical rendering with a gradient across the right edge. The mapping fits 113 compact-source correspondences to IRAC1 on a wider field with a three-pixel tolerance, then rotates and crops to the master. Credit NASA/JPL-Caltech Spitzer, the SINGS team, NASA/IPAC IRSA and the [Legacy Surveys collaboration](https://www.legacysurvey.org/acknowledgment/).

Credit Legacy Surveys / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [survey terms](https://www.legacysurvey.org/acknowledgment/). The archive measurements were reprojected, colour mapped and contrast adjusted.



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
