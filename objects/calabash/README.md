# Calabash Nebula (OH 231.8+04.2)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [calabash-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.14.0/calabash-hubble-layers.zip) (4 MB). Each grayscale layer shows one stretched filter on the master image grid.

Two lobes emerge from a narrow waist. The golden light comes largely from four infrared filters. The blue arcs at the ends are strongest in the optical observations. The colours encode wavelength order.

## Hubble with six filters

The 1320 x 1140 px image covers 66 x 57 arcseconds at 0.050 arcsec per pixel. North points 46.1 degrees left of vertical. The frame uses the ACS sampling of the common field. The infrared measurements have a native sampling of 0.12825 arcsec per pixel and look softer at full scale.

The six calibrated MAST products belong to programme 11580, PI Bruce Balick. The dates and exposure times below come from the FITS headers checked 20 December 2026.

| Filter | Signal | Display colour | Exposure | MAST file |
| --- | --- | --- | ---: | --- |
| F606W | Broad optical light | Blue | 1108 s | hst_11580_04_acs_wfc_f606w_jb1m04_drz.fits |
| F658N | Narrow optical band near 658 nm | Blue toward cyan | 1324 s | hst_11580_04_acs_wfc_f658n_jb1m04_drz.fits |
| F110W | Broad near-infrared light | Yellow-green | 1202 s | hst_11580_08_wfc3_ir_f110w_ib1m08_drz.fits |
| F160W | Broad near-infrared light | Orange | 1202 s | hst_11580_08_wfc3_ir_f160w_ib1m08_drz.fits |
| F164N | Narrow band near 1.64 microns | Orange-red | 1456 s | hst_11580_08_wfc3_ir_f164n_ib1m08_drz.fits |
| F167N | Narrow band near 1.67 microns | Red | 1456 s | hst_11580_08_wfc3_ir_f167n_ib1m08_drz.fits |

ACS/WFC observed on 13 December 2009 and WFC3/IR on 12 October 2009. The narrow filters include continuum light. The layers are unsuitable for quantitative line measurements.

## Processing and comparison

Run `python -I tools/combine_calabash_v3.py` from the workshop root. The script aligns the six drizzled products on eight field stars using rotation, translation and uniform scale. Every star matched in each filter, with offsets below 0.27 output pixels. Isolated invalid detector samples use weighted neighbouring pixels. At least 99.998% of the field has valid samples in every individual band before interpolation.

Revision 3 uses several smoothing scales and directional averages to distinguish faint curved ridges from background noise. It limits the contribution of compact sources to those averages. A separate stretch for faint F160W, F164N and F167N emission reveals the reddish glow around the waist. The red and blue hues are display colours. Fine structure in the faintest parts of the bow is uncertain due to smoothing and low signal. No light from the comparison image enters the composite.

The optical exposures contain faint detector stripes. To measure their level we rotated the registered field by −5.7° and sampled sky strips on both sides of the nebula. Subtracting the row medians revealed the extended lower right bow shock in F658N. We applied stronger smoothing to low-signal optical regions, then stretched each band separately using an inverse hyperbolic sine function. The six grayscale PNG layers store the stretched contributions at 16 bits before colour mixing and highlight compression. Local contrast uses measured intensity. No AI or synthetic structures were used.

The [ESA/Hubble comparison image](https://esahubble.org/images/potw1705a/) shows the same two lobes, dark waist and bright stars. The common six-filter field retains both tips and the small background galaxy at bottom right. The full press frame extends beyond the infrared coverage, so a bright star at the top falls outside this crop. The lower right envelope is fainter and more mottled than in the press image. The infrared sampling limits close inspection. The press image was used only for comparison.

As an independent check, we examined the Hubble WFPC2 F656N image from 4 December 2000, programme 8326, `hst_8326_50_wfpc2_pc_f656n_u5h050_drz.fits` (7600 s). It confirms the faint lower right arc. The brightest structure at the right tip has an apparent offset of about ten output pixels relative to the 2009 F658N exposure, while comparison stars match within about two pixels. The epochs and passbands differ, so this check does not measure expansion. The older data contribute no colour or detail to the composite.

For a slow move, follow the left arc (160, 347) through the waist (461, 460) and toward the right tip (1181, 727). Coordinates start at the upper left. Keep the image around 1320 px wide and limit a short push to about 1500 px.

Data: NASA/ESA Hubble Space Telescope, programme 11580 (PI Bruce Balick), from MAST/STScI. Processing: Mind Margins.
