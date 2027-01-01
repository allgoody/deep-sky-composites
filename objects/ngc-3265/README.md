# D074 · NGC 3265

[Full image · 620 × 620](spitzer-legacy-6-filters.png) · [Hubble core · 722 × 584](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.130.0/ngc-3265-spitzer-layers.zip)

The north-up 620 × 620 master covers the field around ICRS 157.778205°, +28.796389° at 0.262″ per pixel. It combines g and z from Legacy Surveys DR10 with four [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc3265.html) mosaics. The projected infrared maps have a common tangent point and 0.75″ scale, with individual reference pixels and positive weight required. Residual SIP terms were omitted on those grids. The separate g and z files listed in sources.csv contribute finite nonzero samples.

Asinh compression and logarithmic contrast bring out the central light distribution. The intermediate optical intensity is a weighted mixture of g and z. A warm component traces infrared excess where supported by shorter-wave IRAC light, reducing the effect of a faint diagonal feature in the 8 μm field. The isolate mask marks single-filter positive residuals reduced for display. In irac-star a feathered blend uses measured g and infrared light near extreme negative optical values. The control assigns IRAC4, the IRAC2/3 mean and IRAC1 to RGB. The SINGS optical archive reference fits 49 compact-source correspondences to IRAC1 within three pixels on a wider field before cropping.

The separate 722 × 584 view centres on the nucleus at 0.05″ per pixel using Hubble ACS/WFC GO 12591. The short F475W and long F850LP inputs define blue and red, with an intermediate mixture for green. The F475W-spikes and F850LP-spikes masks identify narrow single-filter detector residuals and negative outliers. Only for display, the recipe attenuates these samples using local ratios and measured light in the other filter. Some streaks can remain. After comparing high-pass central structure, the F850LP sampling position was adjusted by +0.5 and +1 pixel along x and y in the unflipped ACS array. The remaining shift by phase correlation is about 0.43 pixel. The Hubble layers and masks share detail_wcs. Their dimensions differ from the main field. The reference detail uses the same SINGS comparison at lower resolution. detail_xywh is null.

The Hubble portion uses 1028 × 908 samples from each archived SCI and WHT plane using FITS header coordinates. The local FITS contain cropped science and weights with a corresponding tangent-plane WCS. Full archive files were not retrieved.

Credit NASA/ESA HST, STScI and MAST, NASA/JPL-Caltech Spitzer, the SINGS team and NASA/IPAC IRSA. Credit Legacy Surveys / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [survey terms](https://www.legacysurvey.org/acknowledgment/). The archive measurements were reprojected, colour mapped and contrast adjusted.



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
