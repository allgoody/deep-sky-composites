# D133 · WISE G051.203-00.739

[Full image · 1960 × 1960](spitzer-4-filters.png) · [Warm dust · 1320 × 1320](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.140.0/wise-g051-203-00-739-spitzer-layers.zip)

The 1960 × 1960 master covers a north-up tangent plane centred on ICRS 292.096543°, 15.8512829° with 0.6″ sampling. Spitzer GLIMPSE IRAC mosaics at 3.6, 4.5, 5.8 and 8.0 μm provide the four inputs. Each map is sampled by its own sky coordinates, with bilinear interpolation among finite measurements.

Short wavelengths trace the blue-white star field. The longer channels add warm diffuse emission. Both views use a separate asinh stretch per band and local contrast at two scales. The central 1320 × 1320 support lowers the contribution of stars to emphasise the dust. Where necessary the display uses a local ratio to IRAC2 for missing IRAC4 and to IRAC4 for missing IRAC3, as indicated by the guide masks. The measured layers preserve the registered inputs. The measured control assigns IRAC4, the IRAC2/3 mean and IRAC1 to RGB. Five missing IRAC2 pixels use a local ratio to IRAC1 in the display only. Two missing IRAC1 samples remain absent in their measurement mask.

Credit NASA/JPL-Caltech Spitzer, the GLIMPSE team and NASA/IPAC IRSA. The [comparison](https://aladin.cds.unistra.fr/AladinLite/?target=292.096543%2015.8512829&fov=0.32666666666666666&survey=CDS/P/allWISE/color) shows AllWISE colour via CDS HiPS. Credit WISE, NASA/JPL-Caltech, UCLA and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
