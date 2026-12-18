# Seyfert's Sextet (Hickson Compact Group 79)

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [seyferts-sextet-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.10.0/seyferts-sextet-hubble-layers.zip) (27 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Four interacting galaxies share the field with a more distant face-on spiral. The apparent sixth member at lower right is a tidal tail. The [Hubble release](https://esahubble.org/images/opo0222a/) identifies the group members.

## Image and coverage

`hubble-4-filters.png` measures 3276 × 3068 pixels. The field spans 2.49 × 2.33 arcminutes, with north about 169.3° clockwise from up. The Hubble archive grid samples 0.0455 arcseconds per pixel. Most of the group falls on the wide-field detectors, whose physical pixels span about 0.10 arcseconds. The resolved detail is closer to a 1500 × 1405 image.

**Coverage warning.** The stepped WFPC2 footprint leaves about 18% of the rectangular frame without data in the upper right. That area is black. The transition at the detector edges tapers into black, so about 79% of the final field has a nonzero weight. All five galaxies and the visible tail fit inside the footprint.

## Observations

Data: Hubble, programme 8717 (PI Sally Hunsberger), from MAST/STScI. Processing: Mind Margins.

WFPC2 observed NGC 6027 on 26 June 2000, visit 01. The programme, PI, access and exposure dates were checked against MAST and the combined FITS products on 18 December 2026. Each file combines four exposures. The F439W observation listing gives 6500 seconds, but the combined FITS file reports 5200 seconds and lists four inputs. The table follows that file.

| Filter | Product | Exposure | Signal | Display colour |
|---|---|---:|---|---|
| F336W | `hst_8717_01_wfpc2_pc_f336w_u63r01_drz.fits` | 5200 s | Near-ultraviolet starlight | Violet |
| F439W | `hst_8717_01_wfpc2_pc_f439w_u63r01_drz.fits` | 5200 s | Blue starlight | Blue |
| F555W | `hst_8717_01_wfpc2_pc_f555w_u63r01_drz.fits` | 2000 s | Visible continuum | Green |
| F814W | `hst_8717_01_wfpc2_pc_f814w_u63r01_drz.fits` | 2000 s | Near-infrared starlight | Red-orange |

## Reproduction

Run in the private workshop from its root.

```powershell
python -I tools/fetch_seyferts_sextet.py
python -I tools/combine_seyferts_sextet.py --layers
```

The four visit files and the reference JPEG total 714.46 MB. The script aligns the filters on the F555W grid using their sky coordinates and measured residual offsets. F814W required about 15 additional grid pixels of correction along the horizontal axis. A separate sky estimate on each detector reduces background steps. The script interpolates across the narrow detector joins from adjacent measurements within each band. It suppresses isolated cosmic rays and smooths faint signal before combining the four layers with one colour per filter. The 16-bit greyscale PNGs and JSON recipe in `hubble/out/layers/` rebuild the master pixel for pixel.

## Comparison

The reference is [Cosmic dance of destruction, opo0222a](https://esahubble.org/images/opo0222a/), NASA/ESA, J. English, S. Hunsberger, S. Zonak, J. Charlton, S. Gallagher and L. Frattare. Reference pixels are used only for checking the framing and appearance. The matched comparison and crops are in `hubble/out/`.

The main dust lane, the blue clumps in the tall galaxy, the background spiral and the broad tail agree with the release. Our dust lane is redder, the spiral arms are bluer and the faint halo is less extensive. At the archive scale the fainter outskirts are mottled. The narrow chip joins near the lower horizontal galaxy and just above the background spiral may show local softness or slight colour shifts. The strongest stars have coloured diffraction spikes. The lower-resolution wide chips limit close-ups.

## Framing for UHD

Coordinates are master pixels from the top left. The edge-on galaxy and its blue clumps are near (1290, 675), the dust lane crosses (1185, 1310), and the background spiral sits near (1810, 1620). Follow the light from (1730, 1910) towards the tail at (2470, 2050). Fit the full image to the 2160-pixel height, with room at the sides. A gentle 1.4× move towards the centre fits all the bright cores and keeps the widest detector pixels near two screen pixels each. Avoid zooming into the chip joins.
