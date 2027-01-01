# DS-495 · Abell 1758A

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- [abell-1758a-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.106.0/abell-1758a-hubble-layers.zip) (297 MB). 3 grayscale layers, 6 masks, measured-only control, source checksums and processing notes. Each supporting field has its own layers, control, masks and processing record. Includes a [2,280 × 1,920 px seven-band eastern concentration](auxiliary/field1-hubble-7-filters.png). Includes a [2,280 × 1,920 px seven-band western concentration](auxiliary/field2-hubble-7-filters.png).

The RGB16 master `hubble-3-filters.png` uses ACS/WFC F435W, F606W and F814W. Two separate WFC3/IR footprints add F105W, F125W, F140W and F160W for the seven-band views. The optical overview preserves the region between the infrared fields. All frames retain the delivered RELICS sampling of 0.06″ per pixel.

| View | Passbands | Size | Centre RA, Dec | Incomplete positions |
|---|---:|---:|---|---:|
| ACS overview | 3 | 5,980 × 2,940 px | 203.194056°, +50.542519° | 35 |
| Eastern concentration | 7 | 2,280 × 1,920 px | 203.223683°, +50.525193° | 38 |
| Western concentration | 7 | 2,280 × 1,920 px | 203.163888°, +50.561841° | 24 |

The optical composition spans the two galaxy concentrations and includes the spiral above them. In separate close views, the near-infrared sampling complements the finer optical structure. Residual changes in sky noise across the original ACS tile edges and stellar diffraction spikes remain visible. The ACS science and weight FITS files have stale embedded checksum cards. The archive MD5 values and independent range checks matched the originals, which were retained unchanged.

## Data and rendering

NASA, ESA and the [RELICS team](https://archive.stsci.edu/hlsp/relics), STScI/MAST. The RELICS products share a mosaic grid. Each frame uses a single rotation and crop, with WCS checks against its corners and centre. The processing records give the output-to-mosaic transforms. PHOTFLAM and PHOTPLAM set the per-band scales before sky subtraction. The palette shifts from blue to warm gold with wavelength. A soft highlight shoulder preserves core structure. Local contrast and faint-signal smoothing are for display.

ACS support requires a finite measurement and a positive weight. The four infrared grids were checked for finite nonzero mosaic samples across each crop without separate infrared weight files. That footprint check does not quantify local depth. Bright isolated spikes without corresponding signal in other images are flagged. White unsupported masks include rejected pixels, with separate white outlier masks identifying the rejection subset. Missing colours borrow from the nearest available band with a local ratio for display only. All positions have at least one measured band. The control is black wherever any band is missing. Individual grayscale layers preserve only supported measurements.

## Comparison and reproduction

[Published RELICS colour image](https://archive.stsci.edu/hlsps/relics/abell1758/color_images/hlsp_relics_hst_acs-wfc3ir_abell1758_multi_v1_color.png) by NASA, ESA and the RELICS team, STScI. The comparison is cropped on the same sky grid. The published palette changes where infrared coverage ends. No reference pixels enter any master.

Restore the originals and ledgers in `hubble/src-images`, including the ACS maps in `supplement`, `official.jpg` and `upper-reference.json`. Run the following commands in table order from the workshop root.

    python.exe -I tools/combine_week4_489_495.py 495 0 --render --export
    python.exe -I tools/combine_week4_489_495.py 495 1 --render --export
    python.exe -I tools/combine_week4_489_495.py 495 2 --render --export

Each view includes its own processing record, native layers, control, masks and dimensions manifest.

## Licence of this image

This image uses [RELICS](https://archive.stsci.edu/hlsp/relics) mosaics, a community high-level science product. MAST licenses these products [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) under its [data use policy](https://archive.stsci.edu/publishing/data-use). Our [CC0 dedication](../../LICENSE.md) covers only our own processing. Commercial use is allowed only if the credit stays with the image.

Keep this credit, the licence link and a note of what you changed:

> NASA/ESA Hubble Space Telescope; RELICS team (doi:10.17909/T9SP45); MAST/STScI, CC BY 4.0. Processing: Mind Margins.
