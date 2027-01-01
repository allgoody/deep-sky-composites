# D026 · NGC 4450

[Full image · 956 × 1280](spitzer-legacy-7-filters.png) · [Infrared arms · 956 × 1280](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.122.0/ngc-4450-spitzer-layers.zip)

The 956 × 1280 master and Spitzer view cover a field centred on ICRS 187.123455°, +17.084944°, north up at 0.262″ per pixel. The main view combines three optical bands (g, r, z) from the DESI Legacy Imaging Surveys DR10 viewer with all four [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc4450.html) channels. The optical field resolves compact stellar sources and dust lanes. Longer wavelength infrared excess adds warm emission. The supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in gold. The native IRAC mosaic sampling is 0.75″ per pixel. The control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB.

Three independent 1800 × 1800 DR10 archive cutouts are stacked without alteration before preparing the data. The SINGS projected mosaics use the shared tangent point and scale with individual reference pixels. Residual SIP terms were omitted on these projected grids. Only pixels with positive IRAC weight and finite values contribute in those bands. Nonzero finite optical map samples are aligned by sky coordinates. In a wider test field the median g and r offsets from IRAC1 were one display pixel right (0.262″), less than half an IRAC pixel. No subpixel correction was applied.

The display uses asinh stretches and local contrast. The isolate mask marks pixels where single-filter positive optical residuals were reduced. In irac-star, a feathered blend uses measured g and infrared light to reduce optical saturation artifacts around stars flagged by extreme negative values. The crop excludes the brightest off-field star streak at the lower right. Some fainter light from the star can remain. The measured layers retain the original registered signals.

The reference shows the SINGS archival B/R/I rendering. The mapping fits 95 compact-source correspondences to IRAC1 on a wider field with a three-pixel tolerance, then crops to the master. The archival optical reference still shows a horizontal streak from the bright star outside the field. Credit the [Legacy Surveys collaboration](https://www.legacysurvey.org/acknowledgment/) including DECaLS and the DECam teams, and NASA/JPL-Caltech Spitzer, the SINGS team and NASA/IPAC IRSA.


Data courtesy [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/), DR10, including DECaLS and the DECam teams.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
