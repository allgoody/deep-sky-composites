# D014 · NGC 584

[Full image · 1024 × 800](spitzer-legacy-7-filters.png) · [Spitzer infrared · 1024 × 800](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.120.0/ngc-584-spitzer-layers.zip)

The 1024 × 800 master and Spitzer-only view cover a field centred on ICRS 22.836465°, −6.868056°, north up at 0.262″ per pixel. The main image combines three optical bands (g, r, z) from the DESI Legacy Imaging Surveys DR10 viewer with all four [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc0584.html) channels. The optical field resolves compact stellar sources. The infrared measurements help trace the bright core. The blue supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in red. The native IRAC mosaics sample at 0.75″ per pixel. The control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB.

Three independent DR10 archive cutouts of 1100 × 900 pixels are stacked without alteration before preparing the data. The SINGS projected mosaics use the shared tangent point and scale with individual reference pixels. Residual SIP terms were omitted on these projected grids. A centroid check on 24–28 stars per band found median IRAC offsets from r of 0.78–1.32 display pixels right and 0.24–0.55 pixels up (at most 0.38″ or half an original IRAC pixel). This small residual was left unchanged. Only pixels with positive IRAC weight and finite values contribute in those bands. Nonzero finite optical map samples are aligned by sky coordinates. The display applies asinh stretches and local contrast. The isolate mask marks pixels where single-filter positive optical residuals were reduced. The z band has suspect central values. In irac-core, a feathered blend progressively replaces bright nuclear light with the measured IRAC1 and IRAC2 signal. The measured layers retain the original registered signals.

The reference is the [Legacy Surveys DR10 viewer](https://www.legacysurvey.org/viewer?ra=22.836465&dec=-6.868056&layer=ls-dr10) matched to this field, an independent rendering of the same optical survey. Its central blue spot is present in the viewer JPEG. Credit the [Legacy Surveys collaboration](https://www.legacysurvey.org/acknowledgment/) including DECaLS and the DECam teams, and the Spitzer SINGS team via NASA/IPAC IRSA.


Data courtesy [DESI Legacy Imaging Surveys](https://www.legacysurvey.org/acknowledgment/), DR10, including DECaLS and the DECam teams.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
