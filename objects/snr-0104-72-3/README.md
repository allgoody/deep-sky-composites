# DS-551 · SNR 0104−72.3 · Revision 2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [snr-0104-72-3-chandra-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.105.0/snr-0104-72-3-chandra-layers.zip) (8 MB). 10 grayscale layers, 1 mask, measured-only control, source checksums and processing notes. Includes a [310 × 310 px ACIS only](auxiliary/chandra-only.png).

The revised **940 × 940 px** RGB16 master `chandra-multi.png` shares the north-up tangent grid and 0.492 arcsec sampling of the first version. The original **310 × 310 px** X-ray companion remains in the parent directory. Its top left is at (295, 300) in the master, counting from (0, 0). The companion keeps its original X-ray colour treatment.

## Observations and display

The NASA/CXC Chandra ACIS-S3 level 2 event lists for ObsIDs 9100 and 9810 came from NASA HEASARC. Their five energy ranges of 370–680, 680–850, 850–1050, 1050–1600 and 1600–4800 eV contribute 5,124, 4,090, 6,352, 6,808 and 17,317 events respectively to this field. The lower endpoint is inclusive. A weighted brightness estimate emphasizes the three middle bands with weights 0.72, 1, 1, 1, 0.28. Gaussian smoothing varies from 2.88 pixels at the bright ridge to 6.6 pixels in the fainter regions. A 10 pixel component preserves diffuse emission, while compact peaks use all bands with finer smoothing. The two higher-energy fractions modulate the violet X-ray colour.

All five infrared planes are from Spitzer SAGE-SMC through NASA/IPAC IRSA. The 3.6 and 4.5 µm IRAC images show the blue-green star field. The green arcs use 5.8 and 8 µm IRAC measurements. Local contrast in the 8 µm image helps isolate structure against the diffuse background. The green contribution is compressed around bright stars and strong red dust emission. MIPS 24 µm supplies the red dust signal in relative units. All five images have complete support on the output grid. These are display colours. Effective area, vignetting and detector response corrections are incomplete, so use the archived data for analysis. Processing by Mind Margins.

The five ACIS and five infrared layers store individually scaled display signals. The ACIS control uses logarithmic groups of unsmoothed counts. The exposure image scales geometric live time to its peak. The mask marks 215,080 positions beyond ACIS coverage. These positions have only infrared contributions. The X-ray display tapers near the detector boundary. The exposure, mask, control and X-ray companion are unchanged from the first revision. The processing JSON lists source hashes and grid parameters. The dimensions CSV records exported image sizes.

## Comparison

The [Chandra release](https://chandra.harvard.edu/photo/2009/snr0104/) credits NASA/CXC/Penn State/S. Park & J. Lee for X-rays and NASA/JPL-Caltech for infrared. A fit of 166 inset stars against 3.6 µm peaks defines the similarity transform saved in the processing record. The comparison uses the 265 × 265 px inset region beginning at (500, 281) and shows a matched 520 × 520 px field starting at (182, 207) in the revised master. Only the comparison panel uses the published image.

## Reproduction

Restore the two ACIS event files, the original IRAC1 and IRAC4 images, the supplementary v2/irac and v2/mips images, SHA ledgers and comparison files under chandra/src-images. Keep the approved companion at chandra/out/chandra-only.png. The recipe imports combine_week4_546_551_552.py and week4_acis_geometry.py. From the workshop root run

    python.exe -I tools/combine_week4_551_v2.py 551 --prepare --force --export
Rebuild the original ACIS-only companion first from the original observations and inputs.

    python.exe -I tools/combine_week4_546_551_552.py 551 --prepare --force --export
