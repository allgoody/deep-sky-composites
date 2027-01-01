# D134 · NGC 3510

[Full image · 576 × 934](spitzer-legacy-6-filters.png) · [Infrared disk · 576 × 934](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.140.0/ngc-3510-spitzer-layers.zip)

The 576 × 934 master covers a north-up tangent plane centred on ICRS 165.930417°, 28.886944° with 0.3″ sampling. Four IRAC Local Volume Legacy (LVL) mosaics and Legacy Surveys optical DR10 cutouts in g and z contribute to the master. IRAC is coarser than this grid. The recipe transforms each map by its own sky coordinates, retaining finite values with positive IRAC coverage and finite nonzero optical measurements.

The main render combines the optical texture and colour of the stars with IRAC light and a warmer component tracing mid-infrared excess. The intermediate optical intensity is a weighted mixture of g and z. Asinh curves compress highlights and local contrast strengthens the inner structure. The isolate mask marks attenuation of single-filter positive optical residuals. The irac-star mask identifies any pixels where a feathered blend uses measured g and infrared light to reduce artifacts near extreme negative optical values or missing z samples. In optical-saturation, high g values trigger use of short-wavelength IRAC measurements. The 576 × 934 supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in gold. The control assigns IRAC4, the IRAC2/3 mean and IRAC1 to RGB. 

Credit NASA/JPL-Caltech Spitzer, the LVL team and NASA/IPAC IRSA. Credit Legacy Surveys / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [survey terms](https://www.legacysurvey.org/acknowledgment/). The archive measurements were reprojected, colour mapped and contrast adjusted. The matched [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=165.930417%2028.886944&fov=0.08416666666666667&survey=CDS/P/PanSTARRS/DR1/color-z-zg-g) shows the g and z colour composite from the Pan-STARRS1 DR1 survey via CDS HiPS, credit the Pan-STARRS1 surveys, PS1 Science Consortium, STScI and CDS.



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
