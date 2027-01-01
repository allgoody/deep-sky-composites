# D038 · NGC 4725

[Full image · 1190 × 1070](spitzer-legacy-6-filters.png) · [Spitzer infrared · 1190 × 1070](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.124.0/ngc-4725-spitzer-layers.zip)

The 1190 × 1070 master and equally sized Spitzer view share a tangent plane centred on ICRS 192.610875°, +25.50075°. The output has 0.48″ sampling with a −21° rotation in its WCS PC matrix, chosen to retain the ring and stay within the weight maps. The master uses two [Legacy Surveys DR10](https://www.legacysurvey.org/acknowledgment/) optical bands (g, z) and the four [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc4725.html) mosaics. Blue stellar knots and the dark lanes come mostly from optical structure. The warmer component follows infrared excess. The supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in gold. The control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB.

Use the g and z cutouts specified in sources.csv. The intermediate optical intensity is a weighted mixture of these bands. A separate r exposure is unnecessary. The SINGS mosaics use the shared tangent point and 0.75″ scale with individual reference pixels. Residual SIP terms were omitted on these projected grids. Only pixels with positive IRAC weight and finite values contribute in those bands. Nonzero finite optical map samples are aligned by sky coordinates. The g mask identifies 907 missing samples near the lower left. All five other bands cover these locations. High-pass phase correlation gave a residual optical to IRAC1 shift of about 0.1–0.13″.

The display uses asinh stretches and local contrast. The isolate mask marks pixels where single-filter positive optical residuals were reduced. In irac-star a feathered blend uses measured g and infrared light to reduce optical saturation artifacts around stars flagged by extreme negative values. Some bright sources remain distorted near the field edge. The measured layers retain the original registered signals.

The reference shows the SINGS archival optical rendering with its original green corner and tile boundaries. The mapping fits 201 compact-source correspondences to IRAC1 on a wider field with a three-pixel tolerance, then rotates and crops to the master. Credit the Legacy Surveys collaboration including DECaLS and the DECam teams, and NASA/JPL-Caltech Spitzer, the SINGS team and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
