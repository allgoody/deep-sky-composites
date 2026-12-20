# N49 in the Large Magellanic Cloud

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [n49-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.14.0/n49-hubble-layers.zip) (14 MB). Each grayscale layer shows one stretched filter on the master image grid.

Hubble WFPC2, 2236 × 2350 px, 0.046 arcsec per output pixel. The field spans approximately 103 × 108 arcsec. North points down and 5.34 degrees to the right. Most filaments lie on the wide chips with approximately 0.1 arcsec native pixels.

| Filter | Principal signal | Display colour | Exposure | Date UT |
|---|---|---|---|---|
| F502N | [O III] | blue with a little green | 800 s | 14 July 2000 |
| F547M | stellar continuum | cool white | 4200 s | 14 November 1998 |
| F656N | Hα | green with a little red | 1000 s | 13 July 2000 |
| F673N | [S II] | red | 1200 s | 14 July 2000 |
| F814W | stellar continuum | warm white | 4400 s | 27 April 1999 |

MAST Hubble Advanced Products

- `hst_8110_01_wfpc2_pc_f502n_u5eg01_drz.fits`
- `hst_6827_02_wfpc2_pc_f547m_u4ya02_drz.fits`
- `hst_8110_01_wfpc2_pc_f656n_u5eg01_drz.fits`
- `hst_8110_01_wfpc2_pc_f673n_u5eg01_drz.fits`
- `hst_6777_51_wfpc2_pc_f814w_u4zk51_drz.fits`

Run `python -I tools/combine_n49_v2.py --layers` from the workshop with all five products in the same source folder. The script aligns the calibrated images with their WCS and common bright stars. It subtracts chip backgrounds, interpolates narrow detector seams and bad columns, rejects compact cosmic rays, reduces noise and stretches each band with asinh. A local contrast adjustment emphasises the shock fronts. The stellar layers use only measured continuum light above the local diffuse background. F547M covers 81.8% of the field and F814W covers 43.5%. Together they cover almost the entire crop. Stars appear neutral where only one continuum band is available. The five 16-bit grayscale layers precede colour mixing, the final contrast adjustment and repairs to saturated cores from their rims.

[Hubble comparison](https://esahubble.org/images/opo0320a/) shows a wider field with additional sky below the lower bright star. The shared line-filter footprint limits our crop. The detached left arc (410, 960), bright right rim (1660, 1020) and long lower strands (1050, 1800) all correspond to the published structure. Our network has strong gold and blue contrast. Coordinates are approximate from top left. The single F502N exposure is affected by cosmic rays. A few faint specks and soft spots may remain near seams. The saturated lower star retains a detector streak, and one diffraction spike meets the crop edge. Stellar hues and relative brightness are for display. Prefer full height at 2160p, hold below 1.35 screen pixels per output pixel and keep any closer move below 1.8× briefly.

Data: NASA/ESA Hubble Space Telescope, programmes 8110 (PI You-Hua Chu), 6827 (PI Shrinivas R. Kulkarni) and 6777 (PI Richard Rothschild), from MAST/STScI. Processing: Mind Margins.
