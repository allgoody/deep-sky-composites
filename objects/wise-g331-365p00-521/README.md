# D151 · WISE G331.365+00.521

[Full image · 1440 × 1440](spitzer-4-filters.png) · [Warm dust · 960 × 960](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.143.0/wise-g331-365p00-521-spitzer-layers.zip)

The 1440 × 1440 master covers a north-up tangent plane centred on ICRS 242.1916399°, -51.1192069° with 0.6″ sampling. Spitzer GLIMPSE IRAC mosaics at 3.6, 4.5, 5.8 and 8.0 μm provide the four inputs. Each map is sampled by its own sky coordinates, with bilinear interpolation among finite measurements.

Short wavelengths trace the blue-white star field. The longer channels add warm diffuse emission. Both views use a separate asinh stretch per band and local contrast at two scales. The central 960 × 960 support lowers the contribution of stars to emphasise the dust. Where necessary the display uses a local ratio to IRAC2 for missing IRAC4 and to IRAC4 for missing IRAC3, as indicated by the guide masks. The measured layers preserve the registered inputs. The measured control assigns IRAC4, the IRAC2/3 mean and IRAC1 to RGB. Isolated missing samples affect nine IRAC1, six IRAC2, three IRAC3 and one IRAC4 positions. For display the short-wave pair supply each other’s missing values by the same local ratio method. Every position has at least three measured channels.

Credit NASA/JPL-Caltech Spitzer, the GLIMPSE team and NASA/IPAC IRSA. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=242.1916399%20-51.1192069&fov=0.34&survey=CDS/P/allWISE/color) shows AllWISE colour via CDS HiPS. Credit WISE, NASA/JPL-Caltech, UCLA and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
