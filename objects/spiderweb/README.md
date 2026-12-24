# Spiderweb Protocluster, revision 2

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- The repository image measures 3,840 × 2,361 pixels. Download the 10,800 × 6,640 master from [spiderweb-webb-4-filters-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.26.0/spiderweb-webb-4-filters-full.png).
- **Filter layers (webb):** [spiderweb-webb-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.26.0/spiderweb-webb-layers.zip) (196 MB). Each grayscale layer shows one stretched filter on the master image grid. The layers match the full 10,800 × 6,640 master. The central comparison is a private review file.

The field spans 5.62 × 3.46 arcminutes at 0.031225 arcsec per pixel. North is 70.98° counterclockwise from up. The bright galaxy near (4933, 3410) and its close neighbours sit slightly left of centre in the 10,800 × 6640 grid. The blue spike pattern to their right belongs to a foreground star.

## Observations

The four public Webb programme 1572 NIRCam mosaics span 18–19 June 2023 UTC. They total 6,529,184,640 bytes. Archive sizes, science and weight geometry, programme and filters were checked. SHA-256 values are in `webb/src-images/week1-sha256.json`. Times in the table are the effective exposures in each header. Some observations were simultaneous.

| Product | Effective time | Principal colour |
|---|---:|---|
| `jw01572-o001_t001_nircam_clear-f115w_i2d.fits` | 3779.344 s | Blue |
| `jw01572-o001_t001_nircam_clear-f182m_i2d.fits` | 1288.416 s | Cyan |
| `jw01572-o001_t001_nircam_f405n-f444w_i2d.fits` | 3779.344 s | Yellow |
| `jw01572-o001_t001_nircam_clear-f410m_i2d.fits` | 1288.416 s | Red |

## Reproduction

Run from the private workshop.

```powershell
& ..\.venv-composites\Scripts\python.exe -I tools\combine_spiderweb_v2_laptop.py --layers
```

The script maps the four science arrays onto a common grid using their WCS and weights. The grid preserves the native short-wave sampling. The longer wavelengths have roughly twice the pixel scale and retain their coarser optical resolution. A small trim removes low-coverage mosaic edges. Isolated missing samples use surrounding pixels in the same band, affecting 25 pixels in F115W, 31 in F182M, three in F405N and none in F410M.

This revision widens the two moving windows that estimate row background from sky pixels after masking bright sources. The broader sample reduces horizontal residuals around large galaxies. A column correction reduces seams. In the upper left, an elevated short-wave column ending near a detector boundary is reduced using its measured rolling median. The revised stretch smooths weak colour fluctuations over a wider neighbourhood and retains finer structure at higher surface brightness. The faint colour balance favours the quieter F115W and F410M channels. In the composite, the overlapping F410M band limits unusually strong isolated F405N responses. Each greyscale layer retains its own stretched data. The RGB image uses a nonlinear stretch and soft highlight roll-off.

The original composite is preserved in the parent directory. The script writes `webb/out/v2/webb-4-filters.png`, its 3840 × 2361 review copy, four 16-bit greyscale layers and a preview. Both colour PNGs have 16-bit RGB channels. The optional `--reuse --preview` flags produce a quick draft using cached planes.

## Review and limitations

The central group, surrounding galaxies and main diffraction spikes register with the [ESA/Webb release](https://esawebb.org/images/weic2428a/). The separate comparison shows a 32.5 × 23.1 arcsecond crop. Faint galaxy margins remain mottled near low-exposure seams. Some horizontal structure persists around bright cores. A narrow horizontal feature crossing the nucleus appears in both long-wave inputs. It may be optical diffraction. Treat it cautiously. The narrow F405N layer retains a detector trail above and to the left of the central group. Background subtraction can reduce very extended light and the display colours are unsuitable for quantitative measurements.

Start with the wide field and move from the blue star at (7081, 3946) toward the Spiderweb core, using coordinates from the top left. The native master has sufficient sampling for a 4K full frame. Short 1.5× and 2× still checks reveal more noise than the wide view. Motion remains untested.

Data: NASA/ESA/CSA James Webb Space Telescope, NIRCam, programme 1572, PI Helmut Dannerbauer, from MAST/STScI. Processing: Mind Margins.

Reference: ESA/Webb, NASA & CSA, H. Dannerbauer.
