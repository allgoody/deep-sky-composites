# Arp 256

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-256-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.9.0/arp-256-hubble-layers.zip) (20 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

Two spiral galaxies share this field. Follow the long, faint arm from the left into the bright arc of the upper galaxy, then down past the blue knots to the dusty core of its companion.

## Observations

Data: Hubble, programmes 10592 (PI Aaron Evans) and 14095 (PI Gabriel Brammer), from MAST/STScI. Processing: Mind Margins.

We checked the MAST records, Hubble Advanced Product headers and ESA/Hubble reference on 18 December 2026. The ACS/WFC data are from visit 02 on 23 May 2006. WFC3/UVIS observed the pair on 7 December 2015 in visit 46.

| Filter | Pivot wavelength | Exposure | Display colour | What it shows |
| --- | ---: | ---: | --- | --- |
| ACS F435W | 432.9 nm | 1,260 s | Blue | Blue starlight, especially from young clusters in the tidal arms |
| WFC3 F673N | 676.6 nm | 1,800 s | Amber | Narrow-band excess from ionised gas, including redshifted hydrogen alpha |
| ACS F814W | 804.8 nm | 720 s | Red-orange | Red and near-infrared starlight, including stars behind some of the dust |

ESA lists F673N by its nominal sulphur designation. At these galaxies' redshift it also passes hydrogen alpha, the line targeted by [programme 14095](https://cosmos.phy.tufts.edu/dustycosmos/). Neighbouring nitrogen emission and residual starlight may contribute.

## Processing

The master `hubble-3-filters.png` measures 3343 x 3249 pixels at approximately 0.050 arcseconds per pixel. North is about 30 degrees left of vertical. We used the sky coordinates in the archive products and refined the alignment against compact features in the [ESA/Hubble reference heic1805a](https://esahubble.org/images/heic1805a/). The three filters yielded 360, 118 and 601 matches in wavelength order, with median residuals of 0.36, 0.47 and 0.44 pixels. The reference contributed positions and framing only. All displayed light comes from the Hubble exposures.

We corrected small ACS background offsets, suppressed single-filter cosmic rays and reduced noise more strongly on faint sky. For the two brightest foreground stars we interpolated across charge bleeds from neighbouring rows in the same filter and reduced colour around the saturated cores. An estimate of the continuum from the two broad filters, scaled by the flux calibrations and pixel areas, leaves the narrow-band excess. We taper this contribution near the WFC3 boundary and in very faint regions. A shared highlight compression, individual inverse hyperbolic sine stretches and local contrast bring out the arcs without washing out both centres.

## Comparison and limitations

The reference (ESA/Hubble & NASA) uses the same three filters. Both nuclei, the curved dust lanes and the knots in the tails agree in full-resolution crops. Our sky is darker and smoother, the inner arc looks more golden and the faintest outer structure is softer. The two brightest foreground stars retain saturated cores, uneven horizontal spikes and some colour at the ends. Grain and occasional isolated detector specks remain at native size.

F435W covers the entire frame. F814W has 148 scattered pixels with zero weight, in groups of at most seven. F673N covers 80.3 percent of the frame, including both galaxies, and drops out at the corners. The corners use the two broad bands only. The narrow-band layer shows the stretched excess and is unsuitable for line photometry.

## Framing

Pixel positions are measured from the top left. The upper nucleus lies near (1522, 1195), the left tidal arc near (960, 1050), the trailing blue clumps near (1870, 1640) and the lower nucleus near (1886, 2271). For 4K, a 2560 x 1440 crop keeps good detail. A 1920 x 1080 crop is the practical limit and begins to look soft. The full-field and close views were tested as still frames only.

## Reproduction

Run from the private lab root.

```powershell
python -I tools/fetch_arp256.py
python -I tools/combine_arp256.py --layers
```

The fetch script uses `hst_10592_02_acs_wfc_f435w_j9cv02_drc.fits`, `hst_10592_02_acs_wfc_f814w_j9cv02_drc.fits`, `hst_14095_46_wfc3_uvis_f673n_icvz46_drc.fits` and the ESA/Hubble JPEG. The combine script saves the master, comparison, native crops, 4K framing tests and three 16-bit greyscale display layers with a JSON reconstruction recipe under `hubble/out/`. It verifies that the saved layers rebuild the composite pixel for pixel.
