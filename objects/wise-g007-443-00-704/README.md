# D061 · WISE G007.443+00.704

[Full image · 2120 × 2120](spitzer-4-filters.png) · [Warm dust · 1420 × 1420](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.128.0/wise-g007-443-00-704-spitzer-layers.zip)

The 2120 × 2120 master uses the four Spitzer IRAC GLIMPSE II mosaics at 3.6, 4.5, 5.8 and 8.0 μm. The output tangent plane is centred on ICRS 269.9344585°, −22.1695667°, north up at 0.60″ per pixel. The recipe maps this grid into the Galactic archive projections with bilinear interpolation. Input coverage is defined by finite measurements. The IRAC3 map contains a small cluster of anomalous samples below −100 adjacent to much brighter pixels. Their unflipped input coordinates are recorded in `excluded_glimpse_3_input_xy`. Three resultant output gaps in IRAC3 are identified in the corresponding mask.

Short wavelengths trace the blue-white star field. The longer channels add warm diffuse emission. Both views use a separate asinh stretch per band and local contrast at two scales. The central 1420 × 1420 support lowers the contribution of stars to emphasise the dust. Where necessary the display uses a local ratio to IRAC2 for missing IRAC4 and to IRAC4 for missing IRAC3, as indicated by the guide masks. The measured layers preserve the registered inputs. The measured control assigns IRAC4, the IRAC2/3 mean and IRAC1 to RGB.

Credit NASA/JPL-Caltech Spitzer, the GLIMPSE team and NASA/IPAC IRSA. The comparison shows the AllWISE colour survey on the same field at 0.75″ sampling via CDS HiPS. Credit WISE, NASA/JPL-Caltech, UCLA and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
