# D020 · NGC 2915

[Full image · 1460 × 1790](hubble-spitzer-9-filters.png) · [Hydrogen emission · 1290 × 810](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.121.0/ngc-2915-hubble-layers.zip)

The 1460 × 1790 master covers the central star-forming region at 0.04554″ per pixel, centred on ICRS 141.54804°, −76.626333°, north 30° right of vertical. The 1290 × 810 supporting view starts at (85,565) and uses Hubble alone to emphasize the star-forming knots and nebulosity.

Five calibrated Hubble WFPC2 images (GO 11987, 1 May 2009, via MAST) supply F336W, F439W, F555W, F656N and F814W. UV and blue light contribute cool tones. Near-infrared stars and the F656N signal contribute warmer light. Pink traces relative F656N excess over an empirical F555W continuum estimate. Residual continuum, noise, detector boundaries and possible line contamination limit its interpretation as Hα. The isolated-spike check flags no optical samples above its local median thresholds. The per-filter spike masks are therefore all black, with no values replaced. Photometric analysis should use the archive files.

The [Spitzer SINGS IRAC](https://irsa.ipac.caltech.edu/data/SPITZER/SINGS/galaxies/ngc2915.html) mosaics supply broader stellar and dust emission. Their native projected sampling is 0.75″. Their shared tangent point and scale are used with individual reference pixels, ignoring residual SIP coefficients on the north-up projected grids. The control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB. Positive weights and finite measurements define usable input samples.

Hubble fields were transformed through sky coordinates. Small residual offsets relative to F814W were checked against compact sources. For F336W and F656N, 25 and 32 peak matches within 10 pixels gave median sample offsets (−2,+2) and (−6,+3) on the final grid. These are applied to the science and weight sampling. The comparison uses the SINGS archival B/R/I rendering. The mapping fits 112 compact source matches to IRAC1 on a wider field with a 3-pixel tolerance, then rotates and scales to the master. Optical and infrared sources may differ between epochs and passbands.

Credit NASA/ESA Hubble, MAST, NASA/JPL-Caltech Spitzer, the SINGS team and NASA/IPAC IRSA.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
