# Messier 78 — Euclid in visible and infrared light

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Licence of this image

**Commercial use is not confirmed.** This applies to every image, preview and layer of this object.

ESA's pages disagree about the data. The [Early Release Observations page](https://www.cosmos.esa.int/web/euclid/ero-credits) calls them "open and free to use" with credit and names no licence. The [ESA archive terms](https://www.cosmos.esa.int/web/esdc/terms-and-conditions) and [IRSA](https://irsa.ipac.caltech.edu/data_use_terms.html), which also serves the files, put Euclid data under CC BY-NC 3.0 IGO and mention no exception. Until ESA confirms, ask data.licences@esa.int before any commercial use.

Our [CC0 dedication](../../LICENSE.md) covers only our own processing. It does not settle this question. Keep this credit, and say what you changed:

> Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 (doi:10.57780/esa-qmocze3). Processing: Mind Margins.

## Release files

Not kept in git; attached to this repository's releases.

- The repository image measures 3,840 × 3,840 pixels. Download the 8,200 × 8,200 master from [m78-euclid-vis-nisp-4-bands-full.png](https://github.com/allgoody/deep-sky-composites/releases/download/v1.24.0/m78-euclid-vis-nisp-4-bands-full.png).
- **Filter layers (euclid):** [m78-euclid-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.24.0/m78-euclid-layers.zip) (409 MB). Each grayscale layer shows one stretched filter on the master image grid. The included README gives the Euclid ERO attribution.

Blue and violet reflection clouds shine through folds of orange-brown dust. The two brightest complexes occupy the centre and the upper edge. A long ridge reaches down towards a prominent foreground star at lower right.

## Archive inputs

Euclid Early Release Observations, ERO-02 led by E. Martín, observation 65790 on 12 October 2023. Four exposures per band. The [IRSA archive](https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/Messier78/ERO-Messier78/) supplied the extended-emission DR3 stacks and both masks from the 2024 ERO release. The six files total 12,672,086,400 bytes. See the [field notes](https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/Messier78/README.txt) and [Cuillandre et al., A&A 697, A6, Appendix B](https://doi.org/10.1051/0004-6361/202450803).

| FITS file | Native scale | Display colour |
|---|---|---|
| Euclid-VIS-ERO-Messier78-LSB.DR3.fits | 0.1″ | blue |
| Euclid-NISP-Y-ERO-Messier78-LSB.DR3.fits | 0.3″ | cyan |
| Euclid-NISP-J-ERO-Messier78-LSB.DR3.fits | 0.3″ | yellow |
| Euclid-NISP-H-ERO-Messier78-LSB.DR3.fits | 0.3″ | red |
| Euclid-VIS-Mask-ERO-Messier78-LSB.DR3.fits | 0.1″ | VIS coverage |
| Euclid-NISP-Mask-ERO-Messier78-LSB.DR3.fits | 0.3″ | NISP coverage |

## Processing

From the private workshop, run the following command.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_m78_laptop.py --stage --layers

The euclid/out directory contains euclid-vis-nisp-4-bands.png in 16-bit RGB, a 3840 × 3840 reduction in euclid-vis-nisp-4-bands-3840.png, preview.jpg and four stretched 16-bit grayscale images in layers/. The original reference is in euclid/src-images/official.jpg. The archive hashes are in euclid/src-images/week1-sha256.json.

The 8200 × 8200 frame covers 41 × 41 arcminutes at the NISP sampling of 0.3 arcseconds per pixel. North is 2° to the right of vertical. The reference was used to measure framing from 280 matched H-band features and compare colour. All sky pixels come from the FITS files.

The script checks the common tangent point and pixel scales. It averages valid 3 × 3 VIS samples and applies the same bilinear projection to all four bands. The mission masks and finite, nonzero data define coverage. Small enclosed holes use their own filter’s median rim value, or the brightest rim sample for saturated cores. The script stops at any large uncovered patch. At the nearest grid points in the final 67,240,000-pixel frame, 205 VIS locations and 1,102 locations per infrared band needed repair. No broad gaps intersect the frame.

Inspection revealed circular pupil reflections in VIS and a short pair of offset spike traces above the central cloud in NISP. The script reduces positive VIS excess at inspected reflection locations using a local fit to the surrounding sky and the shape of the excess. For the two NISP traces, it subtracts a fraction of the coherent signal along each line. It rejects sharp isolated NISP impacts by checking for corresponding peaks in the other filters and interpolating only inside the affected band. For narrow VIS charge trails it measures the excess over the adjacent columns and blends back towards the light on either side. Bright stars retain their optical spikes.

The stretch subtracts individual sky offsets, smooths faint signal and enhances local contrast. The colour mixture before stretching is 75% VIS and 25% Y for blue, equal Y and J for green and 73% H with 27% J for red after per-band scaling. A common inverse hyperbolic sine curve with highlight compression drives brightness. Relative band strengths set colour, with a gentler saturation for bright stars. The exported layers show each band after its own stretch.

## Comparison and use

[ESA’s published view of Messier 78](https://www.esa.int/ESA_Multimedia/Images/2024/05/Euclid_s_new_image_of_star-forming_region_Messier_78) uses VIS, Y and H. This version also includes J. The violet centre is more luminous than the surrounding orange-brown folds, and the prominent star near the bottom looks warmer. At full size, some detector steps, optical reflections, spike traces and isolated particle hits remain visible, especially close to bright stars. For 4K motion, favour the central cloud and avoid magnifying saturated stellar cores. Motion remains untested.

Data from ESA/Euclid/Euclid Consortium/NASA/ERO2024 ([10.57780/esa-qmocze3](https://doi.org/10.57780/esa-qmocze3)). Processing by Mind Margins. See [Euclid Early Release credits](https://www.cosmos.esa.int/web/euclid/ero-credits). This work used the NASA/IPAC Infrared Science Archive, funded by NASA and operated by the California Institute of Technology.

Reference credit — ESA/Euclid/Euclid Consortium/NASA, image processing by J.-C. Cuillandre (CEA Paris-Saclay), G. Anselmi. Reference image available under CC BY-SA 3.0 IGO or ESA Standard Licence.
