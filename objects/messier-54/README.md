# Messier 54

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** [messier-54-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.28.0/messier-54-hubble-layers.zip) (61 MB). Each grayscale layer shows one stretched filter on the master image grid.

The dense core of NGC 6715 lies near the centre of a 4210 × 4130 field. The view spans 210.5 × 206.5 arcseconds at 0.05 arcsec per pixel. The centre is RA 283.764476°, Dec −30.479099°. North lies 3.74° clockwise from up.

## Observations

The four Hubble science files total 1,305,285,120 bytes. Programme 10775, led by Ata Sarajedini, supplies two optical ACS/WFC images. Programme 13297, led by Giampaolo Piotto, adds two WFC3/UVIS measurements seven years later. The input inventory records the archive SHA-256 digests.

| MAST science product | Date | Seconds | Display contribution |
|---|---|---:|---|
| `hst_13297_27_wfc3_uvis_f275w_icau27_drc.fits` | 2013-09-07 | 1920 | Ultraviolet, blue |
| `hst_13297_27_wfc3_uvis_f336w_icau27_drc.fits` | 2013-09-07 | 475 | Near ultraviolet, blue |
| `hst_10775_23_acs_wfc_f606w_j9l923_drc.fits` | 2006-05-25 | 3460 | Optical, blue-white |
| `hst_10775_23_acs_wfc_f814w_j9l923_drc.fits` | 2006-05-25 | 3560 | Near infrared, warm orange |

## Registration and coverage

The [ESA/Hubble comparison](https://esahubble.org/images/potw1145a/) shows the ACS field. A fit to 14,464 peaks located the comparison frame on the F606W grid. Small edge trims keep the optical footprint nearly complete. Five isolated missing F606W samples and seven in F814W receive estimates from adjacent same-band values.

FITS world coordinates give the initial registration. A stellar fit to F606W gives median residuals of 0.067 pixel for F814W (3274 matches), 0.198 for F275W (406) and 0.147 for F336W (1556). Individual stars can move or vary between epochs. F275W covers 60.47% of the field and F336W covers 60.33%. The UV layers are black outside their coverage. Their colour contribution tapers at the boundaries.

## Processing

Run with the isolated interpreter from the workshop root.

    ..\.venv-composites\Scripts\python.exe -I tools\combine_m54_v2_laptop.py --layers

The script removes a median sky level per filter. The optical pair sets brightness and base colour. Confirmed ultraviolet signal adjusts the blue contribution. A spike test suppresses isolated UV events inconsistent with adjacent pixels and the other bands. The display stretch uses an inverse hyperbolic sine, local contrast and a soft shoulder for crowded highlights. This revision lifts the fainter stars with a smoothed light component, gives the near infrared greater weight in the colour ratio and reduces highlight saturation in the core. The four grayscale16 layers record separate stretched bands.

Bright stars caused long horizontal charge trails in the ACS images. A width test protects broad cores. Interpolation within each ACS band reduces narrow trails. Near damaged areas the display lowers colour saturation and gives greater weight to independently registered UV light where both UV measurements exist. No optical layer contains substituted UV pixels. The saturated cores and stars beneath the charge trails cannot be reconstructed reliably. Some residual streaks remain, especially near the outer edges without UV coverage. Avoid photometric use. Native crops and 4K framing stills were checked. Motion remains untested.

Data from the NASA/ESA Hubble Space Telescope via MAST/STScI. Processing by Mind Margins.

Reference credit — ESA/Hubble & NASA.
