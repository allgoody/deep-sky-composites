# D140 · UGC 891

[Full image · 850 × 850](spitzer-legacy-6-filters.png) · [Infrared disk · 850 × 850](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.141.0/ugc-891-spitzer-layers.zip)

The 850 × 850 master covers a north-up tangent plane centred on ICRS 20.32875°, 12.411944° with 0.262″ sampling. Four IRAC Local Volume Legacy (LVL) mosaics and Legacy Surveys optical DR10 cutouts in g and z contribute to the master. IRAC is coarser than this grid. The recipe transforms each map by its own sky coordinates, retaining finite values with positive IRAC coverage and finite nonzero optical measurements.

The main render combines the optical texture and colour of the stars with IRAC light and a warmer component tracing mid-infrared excess. The intermediate optical intensity is a weighted mixture of g and z. Asinh curves compress highlights and local contrast strengthens the inner structure. The isolate mask marks attenuation of single-filter positive optical residuals. The irac-star mask identifies any pixels where a feathered blend uses measured g and infrared light to reduce artifacts near extreme negative optical values or missing z samples. In optical-saturation, high g values trigger use of short-wavelength IRAC measurements. The 850 × 850 supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in gold. The control assigns IRAC4, the IRAC2/3 mean and IRAC1 to RGB. A bright star at the top retains a small halo from the optical measurements.

Credit NASA/JPL-Caltech Spitzer, the LVL team and NASA/IPAC IRSA. Credit Legacy Surveys / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [survey terms](https://www.legacysurvey.org/acknowledgment/). The archive measurements were reprojected, colour mapped and contrast adjusted. The matched [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=20.32875%2012.411944&fov=0.06186111111111112&survey=CDS/P/PanSTARRS/DR1/color-z-zg-g) shows the g and z colour composite from the Pan-STARRS1 DR1 survey via CDS HiPS, credit the Pan-STARRS1 surveys, PS1 Science Consortium, STScI and CDS.



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
