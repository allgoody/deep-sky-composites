# Draco dwarf galaxy

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [draco-dwarf-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.29.0/draco-dwarf-hubble-layers.zip) (29 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes masks/F606W-epoch.png. It identifies the original two-band area and the observing years of the grayscale patches described below.

The field spans 179.5 × 196.9 arcseconds on a 3590 × 3938 grid. The view matches the lower-right Hubble panel of the [Draco dwarf release](https://esahubble.org/images/opo2417a/). Its left panel is a much wider Digitized Sky Survey image, and its upper-right panel shows another field. The full montage is in `hubble/src-images/official.jpg`. The unscaled comparison crop is `hubble/out/official-panel.png`.

## Observations

| Hubble ACS/WFC product | Date | Exposure | Role |
|---|---|---:|---|
| `hst_12966_01_acs_wfc_f606w_jc2z01_drc.fits` | 2013-10-14 | 5,440 s | Blue and luminance |
| `hst_12966_01_acs_wfc_f814w_jc2z01_drc.fits` | 2013-10-14 | 887 s | Red |
| `hst_16737_02_acs_wfc_f606w_jemt02_drc.fits` | 2022-07-05 | 2,148.688 s | Detector gap |
| `hst_17926_01_acs_wfc_f606w_jfjt01_drc.fits` | 2025-10-09 | 7,146 s | Intersection of detector gaps |

The four verified MAST products total 1,645,450,560 bytes. Filenames and SHA-256 values are in `hubble/src-images/week1-sha256.json`. The archive sizes, filters, programmes, science and weight geometries were checked.

## Processing

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_dracodwarf_laptop.py --layers
```

A similarity fit to 80 image features located the lower-right field. The script reprojects calibrated science arrays with their weights at 0.05 arcsec per pixel. North is 35.7° left of vertical. The two 2013 images share the same WCS. The script subtracts smooth sky levels and suppresses likely detector hits in the shallower band after checking for corresponding F606W peaks. An arcsinh stretch and highlight compression retain faint stars and the bright diffraction spikes. The two bands jointly determine colour. No pixels from the public montage enter the image.

Both 2013 images have a gap between the camera chips. The original stretched layers in `hubble/out/layers/` retain these gaps. The RGB master uses only measured F606W in greyscale where either 2013 band is unavailable. The 8-bit `hubble/out/masks/F606W-epoch.png` identifies full colour with 0 and greyscale regions with the last two digits of the observing year.

| Mask value | Pixels | Source |
|---:|---:|---|
| 0 | 13,973,160 | Both 2013 bands |
| 13 | 9,345 | 2013 F606W |
| 22 | 153,029 | 2022 F606W |
| 25 | 1,886 | 2025 F606W |

The greyscale region occupies 1.16% of the image. Colour fades over 14 pixels on the two-band side of the join. The master has no unobserved holes. The 2022 and 2025 images were registered using compact sources. More than 1,380 matches per visit gave residual scatter below 0.15 pixel per axis. The catalogue epochs differ, so individual stars can still shift. A check of compact objects along the join showed no obvious duplication.

## Review

The blue star near (1190, 2300), the warm star near (3030, 3040) and the small spiral at lower right match the reference field. Coordinates start at upper left. Diffraction spikes, a few clipped stellar cores and some low-level mottling remain, especially in the shorter exposure. For a 4K wide view keep the full height. A move from the blue star toward the warm star at 1.5× retains useful detail. A 2× still softens the faintest stars and exposes the colour transition. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Programmes 12966 (van der Marel), 16737 (Sohn) and 17926 (Bennet). Processing by Mind Margins.

Reference credit — NASA, ESA, Digitized Sky Survey, Roeland van der Marel (STScI).
