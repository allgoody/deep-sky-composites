# Hercules Cluster · M13 · DS-385

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [hercules-cluster-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.65.0/hercules-cluster-hubble-layers.zip) (94 MB). 3 grayscale layers, 8 masks, measured-only control, source checksums and processing notes.

The 3,018 × 3,018 px RGB16 image shows the globular cluster NGC 6205 at 0.05 arcsec per pixel. North is 110.5° right of vertical. The composition follows [potw1011a](https://esahubble.org/images/potw1011a/), credited to ESA/Hubble and NASA.

## Measurements and colour

Two NASA/ESA Hubble ACS/WFC visits cover the field. Programme 10349, PI Walter Lewin, observed F435W (1,480 s) and F625W (380 s) on 15 August 2005 in visit 30. Programme 10775, PI Ata Sarajedini, observed F814W (567 s) on 2 April 2006 in visit 57. All three are Hubble Advanced Products single-visit drizzled mosaics. F435W matches the F625W anchor within a median 0.07 px. A similarity transform fitted across 2,931 common stars reduces the F814W offset from 0.35 to 0.07 px.

F435W supplies blue. Green mixes 49% F435W and 51% F625W. Red mixes 48% F625W and 52% F814W where both are reliable. The more strongly saturated F814W band has variable support across the core. The F814W-weight map runs from black for F625W alone to white for the full red mix. The F814W-limited mask marks where the difference between the two stretched red bands was capped at 0.18 before mixing. The measured-only control uses the three-band combination without either adjustment.

The display uses separate asinh curves, colour smoothing and controlled luminance enhancement. Of all positions, 22,451 lack at least one band. Missing F435W or F625W samples use a normalized local average in their own filter. Missing F814W contributes no signal. Isolated single-filter outliers receive local median or weighted-average treatment. Near saturated stars, the F435W and F625W outlier masks also mark column bleed where the display limits the intensity based on side columns six pixels away. Some diffraction spikes and charge trails remain. The true brightness of saturated stars cannot be recovered.

## Files and reproduction

The measured-only control applies the display stretch without cosmetic correction. Positions missing any filter are black in this control. Each 16-bit grayscale layer shows one aligned band before outlier corrections. White marks unsupported positions in the unsupported masks and the areas considered for same-filter display corrections in the outlier masks. These images are intended for visual interpretation. The comparison JPEG contributes no pixels to the reconstruction.

The workshop's hubble/out folder includes inputs.json with source identifiers and checksums, levels.json with scaling parameters, registration.json with candidate fits and image-dimensions.csv with measured dimensions. Restore the drizzled products, prefetch-provenance.json and official.jpg under hubble/src-images. From the workshop root run

    ..\.venv-composites\Scripts\python.exe -I tools/combine_week3_385_406_411.py 385 --stage --force --prepare --level --render --export
