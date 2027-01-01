# D044 · NGC 3773

[Full image · 560 × 520](spitzer-legacy-6-filters.png) · [Hubble central knots · 620 × 530](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.125.0/ngc-3773-spitzer-layers.zip)

The master covers 560 × 520 pixels at 0.262″ per pixel centred on ICRS 174.55404°, +12.111917°, north up. The wider view combines the four [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc3773.html) channels with g and z from the DESI Legacy Imaging Surveys DR10 viewer. The display uses asinh compression and local contrast. A weighted mixture of g and z supplies intermediate optical intensity. Warm hues follow infrared excess. The isolate mask marks pixels where single-filter positive residuals were reduced. The irac-star mask is empty. The control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB.

IRAC uses the common 0.75″ projected mosaic scale and tangent point, individual reference pixels and positive coverage maps. The residual SIP terms were omitted on those grids. Legacy inputs are separate finite, nonzero g and z maps listed in sources.csv. The SINGS optical archive reference fits 108 compact-source correspondences to IRAC1 with a three-pixel tolerance on a wider field before cropping.

The separate 620 × 530 supporting view shows the two central concentrations and dust at 0.045523″ per pixel from Hubble WFPC2 GO 11987 (8 April 2009). F439W and F555W trace blue light. F814W supplies the red continuum and F658N brings out warm emission using a small subtraction of F555W in the display only. This is a relative colour rendering, without quantitative line calibration. All bands have support across their final views. The central high-pass registration is consistent to within 0.6 HST pixel between the four HST filters. The correspondence to the wider field is approximate to about 0.4″. The Hubble filter layers and masks share detail_wcs. Their dimensions differ from the main field. The reference detail uses the same SINGS comparison and therefore has lower resolution. detail_xywh is null.

The Hubble portion uses 688 × 612 pixel subsets from the archived SCI and WHT planes using FITS header coordinates. The local FITS contain cropped science and weights with a corresponding tangent-plane WCS. Full archive files were not retrieved. For source attribution credit NASA/ESA HST, STScI and MAST, NASA/JPL-Caltech Spitzer, the SINGS team, NASA/IPAC IRSA and the [Legacy Surveys collaboration](https://www.legacysurvey.org/acknowledgment/).



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
