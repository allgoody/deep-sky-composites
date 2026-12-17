# Tadpole Galaxy (UGC 10214) - Hubble ACS/WFC

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file `tadpole-hubble-layers.zip` (33 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

The main disc sits near the upper left. A stream of stars runs diagonally toward the lower right, past several bright blue knots. Both pointings are used to keep the visible end of the tail.

## `hubble-3-filters.png`

- 3630 x 4480 pixels at 0.04976 arcsec per pixel. North is 142 degrees left of vertical. The grid follows the centre and orientation of the [ESA/Hubble full-field image heic0206e](https://esahubble.org/images/heic0206e/). The rectangular crop starts at (530, 310) and ends before (4160, 4790) in that 4678 x 5062 reference frame.
- Hubble ACS/WFC programme 8992, PI Holland Ford. Observed 1 and 9 April 2002. Verified on 17 December 2026 using the MAST CAOM observations, product listings and FITS headers. The six public visit files total 2,628,832,320 bytes. The separate ESA reference JPEG (14,675,995 bytes) is used only for comparison.
- Pivot wavelengths are from PHOTPLAM. The exposures in the table are per pointing. The band descriptions follow ESA/Hubble.

| Filter | Pivot | Exposure | Signal | Display RGB |
| --- | ---: | ---: | --- | --- |
| F475W | 474.56 nm | 6980 s | Blue optical starlight | Blue (0.025, 0.10, 1) |
| F606W | 591.99 nm | 4170 s | Broad visible starlight | Green (0.115, 0.79, 0.06) |
| F814W | 804.69 nm | 4270 s | Near-infrared starlight | Red (0.86, 0.11, 0.015) |

| Filter | 1 April | 9 April |
| --- | --- | --- |
| F475W | `hst_8992_03_acs_wfc_f475w_j8cw03_drc.fits` | `hst_8992_53_acs_wfc_f475w_j8cw53_drc.fits` |
| F606W | `hst_8992_04_acs_wfc_f606w_j8cw04_drc.fits` | `hst_8992_54_acs_wfc_f606w_j8cw54_drc.fits` |
| F814W | `hst_8992_04_acs_wfc_f814w_j8cw04_drc.fits` | `hst_8992_54_acs_wfc_f814w_j8cw54_drc.fits` |

## Rebuild from the lab root

```powershell
python -I tools/fetch_tadpole.py --list
python -I tools/fetch_tadpole.py
python -I tools/combine_tadpole.py --layers
```

The build writes to `objects/tadpole/hubble/out/`. Use `--reuse` only with unchanged data and mosaic settings. The three 16-bit grayscale layers in `out/layers/` already include the common brightness stretch. The reduced blur files and JSON describe how to reconstruct the display image. Use the original FITS files for photometry.

The two fields share a grid calculated from their sky coordinates. In each band the lower quartile of the 64 px tile medians sets an initial sky level. The median difference in the well-exposed overlap brings the second field to the first field's baseline. The weight maps determine the contribution of each visit with a 68 px fade inside its boundary. All three bands have positive coverage throughout the crop.

A diffraction spike from a star above the crop crossed the top edge near x = 2881. A 49 px running median along its axis, relative to flanking sky strips, isolates the positive excess in each band. The subtraction tapers out over the last 160 px. For isolated cosmic rays, a 9 px median replaces sharp outliers above eight noise units only when the two other bands have no comparable peak. Faint regions blend into a 1.75 px Gaussian below ten noise units. To soften false colour from differing diffraction rings, areas with adjacent pixels above 6000 noise units in all three bands receive 1.6 px smoothing within a feathered 11 px radius.

The bright regions set the relative band levels. All three filters receive the same brightness-dependent asinh stretch. Local contrast, saturation and a soft shoulder complete the image.

## Comparison and camera moves

Compared at full resolution with heic0206e. The disc, dust lane, outer arm, individual blue knots and diffuse end of the tail match. Our colour assignment gives a warmer nucleus, bluer knots and darker sky. The exposed field is trimmed to omit the stepped detector edges and very bright stars at the outer boundary. The reference has a brighter diffuse background and more conspicuous very faint galaxies.

The field edges have lower exposure. Slightly more grain is visible in the faint outer tail at 1.5x, and the brightest star cores are soft. The 4K checks show no open gap or conspicuous seam. The reference has small positional offsets, particularly near the corners, so comparison crops are approximate. Diffraction spikes on stars within the frame remain visible.

- Coordinates start at the upper left of the master. Start near the disc at (975, 1000), follow the first bright concentration at (2370, 2465) and the next near (2870, 3100), then reach the faint tip near (3230, 3910).
- The whole portrait fits a 4K frame at 0.482x. For a held detail prefer 1x. Limit a short push to 1.5x with a 2560 x 1440 crop. The disc and tail each have a separate 3840 x 2160 Lanczos check in `push-4k.png` and `tail-4k.png`. Motion has not been tested.
- `compare.jpg` shows our frame on the left. The saved grayscale layers and recipe reproduce the 8-bit master in the CPU check.

Data: Hubble, programme 8992 (PI Holland Ford), from MAST/STScI. Processing: Mind Margins.
