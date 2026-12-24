# Uranus · moving moons

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (webb):** [uranus-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.25.0/uranus-webb-layers.zip) (1 MB). Each grayscale layer shows one stretched filter on the master image grid. The ZIP includes the measured moon positions and the six input file digests.

The 566 × 409 close-up shows the rings and north polar cap. It covers 17.4 × 12.6 arcseconds at 0.030755 arcsec per pixel. Celestial north is 6.6° clockwise from up. The full-resolution planetary disc spans approximately 120 pixels.

## Observations

JWST NIRCam programme 2739, PI Klaus M. Pontoppidan, observation 011. All four MAST moving-target mosaics have 1825.25 seconds of effective integration per filter. The mosaics total 1,645,338,240 bytes. Two short calibrated F140M exposures add 235,152,000 bytes. The six hashes are in `inputs-sha256.json`.

| Product | UTC interval | Display colour |
|---|---|---|
| `jw02739-o011_t002_nircam_clear-f140m_i2d.fits` | Sep 4 22:10–23:34 | Blue |
| `jw02739-o011_t002_nircam_clear-f210m_i2d.fits` | Sep 4 22:34–Sep 5 00:15 | Cyan |
| `jw02739-o011_t002_nircam_clear-f300m_i2d.fits` | Sep 4 22:10–23:34 | Yellow |
| `jw02739-o011_t002_nircam_clear-f460m_i2d.fits` | Sep 4 22:34–Sep 5 00:15 | Orange |

All times are in 2023. The four images have nonzero exposure throughout the crop. No additional visit contributes.

## Short exposures and independent check

Both frames are 85.894-second NRCB1 integrations from the same observation on 4 September 2023.

| Exposure | UTC start | Use |
|---|---|---|
| `jw02739011001_02101_00003_nrcb1_cal.fits` | 22:18:42.326 | Moon signal and positions |
| `jw02739011001_02101_00004_nrcb1_cal.fits` | 22:23:00.053 | Independent motion check |

The script projects the two calibrated frames using each frame's moving-target coordinates and distortion model. It subtracts the F140M mosaic to detect sources lost in stacking. Nine compact peaks passed the brightness, size and motion checks in both frames. They moved clockwise by 4.7–5.8 pixels tangentially in 257.727 seconds. Their radial shifts were below one pixel.

Only the first short frame contributes moon light. The script subtracts the local sky, keeps measured positive residuals above 2.5 times the estimated noise in each aperture and smooths that signal at 0.77 pixel. These measurements enter the blue contribution and F140M layer. The positions are observed at a different epoch from the release image. Two weaker possible detections fell below the 4 MJy/sr peak cutoff and were left out. No individual satellite names are assigned.

Each row in `motion.json` contains the first and second measured x and y positions, the two residual peaks in MJy/sr and the tangential displacement in pixels. Coordinates start at the upper left.

## Reproduction

From the private workshop, run the following command.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_uranus_moons_laptop.py --layers
```

The script verifies the moving-target WCS correction and registers each filter at its mean target coordinates. The outer ring centres agree within 0.3 pixel in the four bands. The sky projection retains the short-wave pixel scale. The long-wave data have about 0.063 arcsec sampling. An arcsinh stretch reveals the rings. The disk stretch blends in according to the measured F140M and F460M light, preserving the contrast between the bright limb and polar cap. The script writes the 16-bit RGB PNG, four greyscale 16-bit layers and preview to `webb/out/v2/`.

## Review and limitations

The [Webb reference](https://esawebb.org/images/weic2332a/) combines individual exposures to compensate for rotation and moon motion. The archive stacks follow the planet, spanning just over two hours. Planetary rotation can smear cloud detail. The moons were largely rejected in the stacks. This revision recovers nine directly from an individual exposure while keeping the planet and rings from the first pass. Faint residual striping and diffraction rays are visible in the sky.

For a 4K frame, use the close-up as an inset. Keep the centre at (278, 212) measured from the top left. The native image is small. At 2× the rings soften visibly. Motion remains untested.

Data: JWST NIRCam, programme 2739, PI Klaus M. Pontoppidan, from MAST/STScI. Processing: Mind Margins.

Reference: NASA, ESA, CSA, STScI.
