# D128 · NGC 4559

[Full image · 760 × 1220](spitzer-legacy-6-filters.png) · [Infrared spiral · 760 × 1220](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.139.0/ngc-4559-spitzer-layers.zip)

The 760 × 1220 master and equally sized Spitzer view share a tangent plane centred on ICRS 188.99037°, 27.95975°, sampled at 0.49″. The master uses two Legacy Surveys DR10 optical bands (g, z) and the four [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc4559.html) mosaics. The intermediate optical intensity is a mixture of g and z. The warmer component follows infrared excess. The supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in gold. The control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB.

The projected SINGS mosaics use the shared tangent point and 0.75″ scale with individual reference pixels. Residual SIP terms were omitted on these projected grids. Only pixels with positive IRAC weight and finite values contribute in those bands. Nonzero finite optical map samples are aligned by sky coordinates. The coverage masks record missing samples in g (2). The field follows the spiral, rotated 24 degrees from the sky axes. Its northern arm continues beyond the frame. The z-guide mask marks missing g samples guided by the local g to z ratio. The optical-saturation mask flags stars where a blend of registered IRAC1 and IRAC2 scaled by local optical ratios reduces detector bleeding. The IRAC1-column and IRAC2-column masks trace a dark detector stripe near the bright star. For display only, a tapered lower bound based on smoothed neighbouring samples nine pixels to each side suppresses the stripe in both views. The control and layers preserve the registered measurements.

The display uses asinh stretches and local contrast. The isolate mask marks pixels where single-filter positive optical residuals were reduced. In irac-star a feathered blend uses measured g and infrared light to reduce optical saturation artifacts around stars flagged by extreme negative values. The measured layers retain the original registered signals.

The reference shows the SINGS archival optical rendering. The mapping fits 97 compact-source correspondences to IRAC1 on a wider field with a three-pixel tolerance, then crops to the master. Credit the Legacy Surveys / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [survey terms](https://www.legacysurvey.org/acknowledgment/). The archive measurements were reprojected, colour mapped and contrast adjusted. Other credits include the Legacy Surveys team, NASA/JPL-Caltech Spitzer, the SINGS team and NASA/IPAC IRSA.



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
