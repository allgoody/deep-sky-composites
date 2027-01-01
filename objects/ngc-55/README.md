# D146 · NGC 55

[Full image · 1930 × 530](spitzer-legacy-6-filters.png) · [Infrared disk · 1930 × 530](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.142.0/ngc-55-spitzer-layers.zip)

The 1930 × 530 master covers a tangent plane rotated by 11° to follow the infrared field centred on ICRS 3.723333°, -39.196667° with 1″ sampling. Four IRAC Local Volume Legacy (LVL) mosaics and Legacy Surveys optical DR10 cutouts in g and z contribute to the master. The display scale oversamples the instrumental resolution. The recipe transforms each map by its own sky coordinates, retaining finite values with positive IRAC coverage and finite nonzero optical measurements.

The main render combines the optical texture and colour of the stars with IRAC light and a warmer component tracing mid-infrared excess. The intermediate optical intensity is a weighted mixture of g and z. Asinh curves compress highlights and local contrast strengthens the inner structure. The isolate mask marks attenuation of single-filter positive optical residuals. The irac-star mask identifies any pixels where a feathered blend uses measured g and infrared light to reduce artifacts near extreme negative optical values or missing z samples. In optical-saturation, high g values trigger use of short-wavelength IRAC measurements. The 1930 × 530 supporting view uses IRAC only, with shorter wavelengths in blue and longer wavelengths in gold. The control assigns IRAC4, the IRAC2/3 mean and IRAC1 to RGB. The g-guide mask identifies 1,905 missing g samples whose display uses the local g-to-z ratio applied to registered z measurements. All other filters cover the whole frame. The wide common infrared field shows the main disk and cuts the faint eastern outskirts. The original optical images are sampled at 1.4″.

Credit NASA/JPL-Caltech Spitzer, the LVL team and NASA/IPAC IRSA. Credit Legacy Surveys / D. Lang (Perimeter Institute), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), [survey terms](https://www.legacysurvey.org/acknowledgment/). The archive measurements were reprojected, colour mapped and contrast adjusted. The matched [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=3.723333%20-39.196667&fov=0.5755555555555556&survey=CDS/P/DSS2/color) shows DSS2 colour via CDS HiPS, credit STScI and the photographic sky survey teams.



## Licence and credit for viewer data

Keep the following credit visible and unaltered under the [Legacy Surveys terms](https://www.legacysurvey.org/acknowledgment/). The [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) applies to the viewer data. Our CC0 dedication covers only our own processing.

> Legacy Surveys / D. Lang (Perimeter Institute)

Mind Margins registered and stretched the viewer data for a composite. See the field notes for the bands used.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
