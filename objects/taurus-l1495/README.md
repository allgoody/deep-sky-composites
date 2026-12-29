# DS-312 · Taurus L1495

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [taurus-l1495-spitzer-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.86.0/taurus-l1495-spitzer-layers.zip) (54 MB). 5 grayscale layers, 5 masks, measured-only control, source checksums and processing notes. Both [IRAC](spitzer-4-filters.png) and [IRAC + MIPS](spitzer-3-filters-mips.png) are available at 4,080 × 1,570 px, with independent controls.

**4080 × 1570 px** at 1.22″ per pixel. The 16-bit RGB master is `spitzer/out/spitzer-4-filters.png`.

## Rendering and coverage

The Spitzer Taurus Legacy survey IRAC long mosaics span four passbands at 3.6, 4.5, 5.8 and 8.0 μm. All four overlap both cluster cores. Four tiles per channel are weighted by positive coverage (>0.15) and detector-edge taper after a robust median sky match in overlaps. The top 40 pixels of the north-up tangent grid are trimmed to avoid uncovered corners. Local sky subtraction with a 43-pixel median on channels 3 and 4 suppresses scan boundaries but also attenuates broad emission. The asinh display maps short bands to blue and green, the longest wavelengths to red. Bright sources show genuine instrumental saturation, diffraction and scan residuals.

The second 4080 × 1570 px view, spitzer-3-filters-mips.png, uses 3.6 μm as blue, 5.8 μm as green and 24 μm as red. Both epochs of MIPS tiles 9, C and G were combined after sky matching. The 2.45″ MIPS samples are resampled on the IRAC grid. Green-only peaks are softly attenuated in the colour blend to limit detector trails. Weak MIPS signals taper at coverage gaps to limit edge artifacts. Near the saturated 24 μm point source the display interpolates over small holes. In measured-only-mips.png positions with any missing passband are black. See processing.json for separate support counts. Saturation near the brightest source and striping remain visible.

The comparison is a small figure from a different survey using 3.6, 5.8 and 24 μm. The framing is approximate.

Bilinear registration uses calibrated science data with coverage checks. White in the per-filter support masks marks valid data. Any rejected masks mark exclusions in white. The 16-bit display layers are black where unsupported. The colour display may use local estimation over small gaps. The measured-only control matches the master except at 12,628 positions with incomplete filter support. Those are black in the control. 0 positions lack all bands. Nonlinear display layers are unsuitable for photometry.

## Calibrated science inputs

| Filter | Product | Observation date | Header seconds |
|---|---|---|---:|
| ch1 | `supplement/tau2scanC1_irac_ch1_long_mosaic.fits` | 2007-03-30T19:13:25.627 | mosaic |
| ch1 | `supplement/tau9_irac_ch1_long_mosaic.fits` | 2005-02-20T17:01:49.933 | mosaic |
| ch1 | `tau2scanA_irac_ch1_long_mosaic.fits` | 2007-03-28T18:31:08.332 | mosaic |
| ch1 | `tau2scanG1_irac_ch1_long_mosaic.fits` | 2007-03-29T11:53:04.932 | mosaic |
| ch2 | `supplement/tau2scanC1_irac_ch2_long_mosaic.fits` | 2007-03-30T19:13:25.627 | mosaic |
| ch2 | `supplement/tau9_irac_ch2_long_mosaic.fits` | 2005-02-20T17:01:49.933 | mosaic |
| ch2 | `tau2scanA_irac_ch2_long_mosaic.fits` | 2007-03-28T18:31:08.332 | mosaic |
| ch2 | `tau2scanG1_irac_ch2_long_mosaic.fits` | 2007-03-29T11:53:04.932 | mosaic |
| ch3 | `supplement/tau2scanC1_irac_ch3_long_mosaic.fits` | 2007-03-30T19:13:25.627 | mosaic |
| ch3 | `supplement/tau9_irac_ch3_long_mosaic.fits` | 2005-02-20T17:01:49.933 | mosaic |
| ch3 | `tau2scanA_irac_ch3_long_mosaic.fits` | 2007-03-28T18:31:08.332 | mosaic |
| ch3 | `tau2scanG1_irac_ch3_long_mosaic.fits` | 2007-03-29T11:53:04.932 | mosaic |
| ch4 | `supplement/tau2scanC1_irac_ch4_long_mosaic.fits` | 2007-03-30T19:13:25.627 | mosaic |
| ch4 | `supplement/tau9_irac_ch4_long_mosaic.fits` | 2005-02-20T17:01:49.933 | mosaic |
| ch4 | `tau2scanA_irac_ch4_long_mosaic.fits` | 2007-03-28T18:31:08.332 | mosaic |
| ch4 | `tau2scanG1_irac_ch4_long_mosaic.fits` | 2007-03-29T11:53:04.932 | mosaic |
| MIPS24 | `supplement/mosaic9_mips_24um_epoch1.fits` | 2005-02-28T01:36:23.009 | mosaic |
| MIPS24 | `supplement/mosaic9_mips_24um_epoch2.fits` | 2005-02-28T06:00:52.606 | mosaic |
| MIPS24 | `supplement/mosaicC_mips_24um_epoch1.fits` | 2007-02-23T09:11:34.789 | mosaic |
| MIPS24 | `supplement/mosaicC_mips_24um_epoch2.fits` | 2007-02-23T17:41:32.648 | mosaic |
| MIPS24 | `supplement/mosaicG_mips_24um_epoch1.fits` | 2007-02-26T22:14:15.189 | mosaic |
| MIPS24 | `supplement/mosaicG_mips_24um_epoch2.fits` | 2007-02-27T06:52:25.868 | mosaic |

Data from the [Taurus Spitzer Legacy Survey](https://doi.org/10.26131/IRSA434), Rebull et al. (2010), via NASA/IPAC Infrared Science Archive. The Spitzer Space Telescope was operated by the Jet Propulsion Laboratory, California Institute of Technology under a contract with NASA. Reference credit to Gutermuth et al. (2009), Figure 6, upper left panel, Young Cluster Survey AOR 3653376. The [published reference](https://arxiv.org/pdf/0906.0201#page=45) appears at right in `pair.jpg`. No published image intensities enter the science render.

## Rebuild

Restore the products and SHA-256 manifests to `spitzer/src-images/`, preserving the supplement subdirectory where present. For private comparison render page 45 of the cited arXiv PDF using pdftoppm -f 45 -l 45 -r 504 -singlefile -x 744 -y 1782 -W 1398 -H 552 -jpeg gutermuth.pdf official into src-images. From the workshop root with its Python environment active run

```powershell
python -I tools/combine_week3_312_329_330.py 312 --prep --render --export
```
