# D032 · NGC 625

[Full image · 1058 × 446](spitzer-4-filters.png) · [Hubble inner field · 1160 × 530](auxiliary/detail.png)

[Download layers, masks, support images, control and source records](https://github.com/allgoody/deep-sky-composites/releases/download/v1.123.0/ngc-625-spitzer-layers.zip)

The wide view and detail are independent observations on two different north-up grids. The [Legacy Surveys DR10](https://www.legacysurvey.org/viewer?ra=23.769167&dec=-41.436111&layer=ls-dr10) optical g/r/z rendering provides a matched comparison for each. The archive rendering has lower angular resolution than Hubble and some bright-source artifacts. Reference images supply no display pixels.

## Spitzer master

The 1058 × 446 wide field is centred on ICRS 23.769167°, −41.436111°, with 0.262″ display sampling. Four channels of [Spitzer Local Volume Legacy](https://irsa.ipac.caltech.edu/data/SPITZER/LVL/) were aligned from the original 0.75″ projected mosaics using the header sky coordinates. Positive coverage and finite values are required. All four cover all 471,868 output positions. IRAC1 and IRAC2 contribute blue tones. The long-wavelength excess from IRAC4 and IRAC3 appears warm. The measured-only RGB control assigns IRAC4, mean IRAC2/3 and IRAC1 to RGB. Credit NASA/JPL-Caltech, LVL and NASA/IPAC IRSA.

## Hubble detail

The 1160 × 530 detail uses only Hubble WFPC2 observations from 23–24 September 2000, programme 8708, via MAST. The image covers the bright complex just east of the centre at 0.04554″ sampling. F555W and F814W define the stellar field. F656N and F487N provide Hα and Hβ contrast relative to a scaled F555W estimate. Nebular colours are illustrative. Noise, stellar continuum, chip boundaries, residual registration offsets and other line emission can affect them. Credit NASA/ESA Hubble and MAST.

The detector footprint limits this common field. Compact sources and image correlation indicated residual shifts relative to F814W. After sky reprojection, sample offsets in display pixels are (−1,+1) for F555W and (−6,−39) for the narrow bands. The two separated bright check stars agree in the registered narrow bands within a few pixels. Small detector gaps remain, with 112 unsupported positions in F487N, 29 in F555W, 48 in F656N and 30 in F814W. All four contribute at 614,612 positions and at least one contributes at another 187. All four masks are zero only at (81,61). Display smoothing uses only supported neighbours and renormalizes by their contribution. The registered layers retain the gaps.

The IRAC layers, masks and control follow wcs_anchor. The four Hubble layers and masks follow detail_wcs. Because the detail is independent, detail_xywh is null. The comparison uses the corresponding mapping from each grid into the [Legacy Surveys](https://www.legacysurvey.org/acknowledgment/) release rendering.

Independent RGB16 processing by Mind Margins. Reference images were used for visual comparison and framing only. The ZIP includes display-layer metadata, input URLs and checksums. Consult the original archive observations for quantitative use.
