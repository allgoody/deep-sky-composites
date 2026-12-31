# D003 · RCW 79

[Full image · 2440 × 2440](spitzer-4-filters.png) · [Detail · 906 × 860](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.118.0/rcw-79-spitzer-layers.zip)

A shell of warm dust around an H II region. **2440 × 2440 px** on the Galactic grid at 0.6 arcsec per pixel. The field spans 24.4 arcmin with north about 11° left of vertical. The **906 × 860 px** supporting view isolates the smaller bubble in the lower rim, starting at (668, 1260), with mild local contrast enhancement.

NASA Spitzer Space Telescope, IRAC 3.6, 4.5, 5.8 and 8.0 µm. [GLIMPSE I v2.0](https://irsa.ipac.caltech.edu/data/SPITZER/GLIMPSE/) via NASA/IPAC IRSA. [Spitzer sig05-001a](https://www.spitzer.caltech.edu/image/sig05-001a-the-infrared-view-of-rcw-79) courtesy NASA/JPL-Caltech/E. Churchwell (University of Wisconsin-Madison).

The crop begins at (780, 1980) in each vertically reversed mosaic. There is no rotation or change of sampling. A star match to the press view checked the translation with 828 inliers. The control orders channel 4, the average of channels 2 and 3, and channel 1 as red, green and blue. In the display, channels 4 and 3 supply the warm shell, while channels 1 and 2 distinguish the stars in cyan. A small Gaussian smoothing before independent background subtraction and asinh curves reduces sensor grain.

The GLIMPSE files contain science intensities without separate exposure maps. Coverage records finite input only. Channels 1 through 4 lack 40, 21, 7 and 13 samples respectively. None of these omissions leaves a pixel without support in every channel. Bright point sources can show short spikes, colour differences or saturated cores. No synthetic stellar cores were inserted.

The soft shoulder compresses the brightest individual channels. In the master 553 individual channel values round to the 16-bit ceiling. No pixel reaches the ceiling in all three channels together. The supporting detail has no channel at the ceiling.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
