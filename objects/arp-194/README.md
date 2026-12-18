# Arp 194 — The blue fountain

> Published from our private workshop repository. Script names and paths such as `tools/...` and `objects/...` in this file refer to that repository; the method is described in this repository's README.

## Release files

Not kept in git; attached to this repository's releases.

- **Filter layers (hubble):** release file [arp-194-hubble-layers.zip](https://github.com/allgoody/deep-sky-composites/releases/download/v1.10.0/arp-194-hubble-layers.zip) (6 MB). Each filter's stretched image as its own grey picture on the master's pixel grid, with a JSON file giving each filter's colour and level and the finishing steps, so the image can be rebuilt filter by filter.

This Hubble view shows two bright nuclei in the disturbed northern system. A string of young star clusters traces a blue arc down the frame towards the southern galaxy. The apparent connection is a projection in the Hubble Heritage interpretation. The southern galaxy lies behind the stream.

## Observations

Data: Hubble, programme 11956 (PI Keith S. Noll), from MAST/STScI. Processing: Mind Margins.

The three combined WFPC2 filter images from two visits are public Hubble Advanced Products (single-visit mosaics). MAST observation records, FITS headers and the [Hubble Heritage reference](https://esahubble.org/images/heic0906a/) were checked on 18 December 2026.

| Band | Light | Display | Date (UTC) | Integration | MAST product |
|---|---|---|---|---:|---|
| F450W | Optical B, strong in young star clusters | Blue | 2009-01-14 | 8,800 s | `hst_11956_2a_wfpc2_pc_f450w_ub962a_drz.fits` |
| F606W | Broad optical V, visible starlight | Green | 2009-01-19 | 4,000 s | `hst_11956_2b_wfpc2_pc_f606w_ub962b_drz.fits` |
| F814W | Near infrared I, longer wavelength starlight | Red | 2009-01-19 | 4,000 s | `hst_11956_2b_wfpc2_pc_f814w_ub962b_drz.fits` |

## Image

`hubble-3-filters.png` measures 1,238 × 1,522 pixels. North is about 35.2° left of vertical. The display scale is 0.0601 arcseconds per pixel. The field spans 74.4 × 91.5 arcseconds. The archive grid samples at 0.0455 arcseconds per pixel, but the galaxies fall on WF2 and WF3 with physical pixels of about 0.10 arcseconds. The dimensions reflect the Hubble Heritage framing with 16 pixels trimmed on either side to remove areas of low detector coverage.

The three bands are projected from their own astrometric grids. F606W sets the geometry. A fit to common sources in the comparison JPEG corrects the rounded centre and scale of the published field. Matching compact features to F606W corrects small shifts in both F450W and F814W. The median residuals are 0.27 and 0.50 display pixels respectively. All signal and colour come from the FITS science planes.

All three bands have nonzero weight throughout the retained field, including the detector seam through the cluster stream. The measured sky in faint 50-pixel cells sets the pedestal and noise per filter. A cross-band check rejects isolated one-filter cosmic rays. The shared asinh stretch preserves relative intensities. Weak diffuse light gets stronger smoothing than bright knots, determined by local signal above the sky noise and the compact excess over a broader blur. Colour fades towards grey at low signal and in bright highlights. No deconvolution, learned upscaling or painted detail was used.

## Build

From the workshop root, run

```powershell
python -I tools/fetch_arp194.py
python -I tools/combine_arp194.py --layers
```

The downloads include three full FITS products and the comparison JPEG. The total is 775.9 MB. Use `--reuse` on the second command to repeat the stretch from the clean grid. The three 16-bit greyscale display layers and `layers.json` reproduce the master exactly.

## Comparison

The reference is [heic0906a](https://esahubble.org/images/heic0906a/), NASA, ESA and the Hubble Heritage Team (STScI/AURA). The full comparison and matched crops are in `hubble/out/comparison.jpg` and `hubble/out/crops.jpg` in the workshop.

The curving dust lane, double nucleus, blue clusters and southern spiral match the reference. Our sky is darker, the blue knots are more saturated and the nuclei are warmer. The WFPC2 wide chips soften individual clusters. Some faint background sources are less conspicuous, with slight mottling in the outskirts and reduced detail in the brightest knots. At full size the detector boundary crosses the stream near y = 740. The dithered coverage preserves the knots there without an obvious dark stripe.

## Framing

Coordinates measured from the top left. The two upper nuclei are near (555, 442) and (630, 255). The trail runs past (692, 735) and (608, 931) toward the southern galaxy near (595, 1100). In a UHD frame, fit the full height at 2,160 pixels. A brief 1.4× push from that view gives about 3.3 screen pixels per physical detector pixel. Larger crops reveal the limited resolution. Only still frames were tested.
