# Orion Nebula (`M42` / `PID 1083`): Data Quality of the Public Mosaics

> **Data:** Level 3 coadds and Level 4 catalogs of Program 1083, `RomanCAL 1.2.0`, `roman_wfi_photom_0097.asdf`, `0.0550″` per pixel.  
> **Scripts:** [`11_coadd_integrity_and_registration.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/11_coadd_integrity_and_registration.py), [`10_passbands_and_isochrones.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/10_passbands_and_isochrones.py), [`14_spike_veto_audit.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/14_spike_veto_audit.py)

> **Revised December 15, 2026.** The first version of this page missed the misaligned images of Section 1 and overstated the zero-point offsets of Section 3.

---

## 1. Misaligned Images Inside the Mosaics

Each Level 3 skycell combines one to three detector images. In the cluster field some of them are misaligned by up to **1.7″** (30 to 32 pixels) in `F213` and 0.8″ in `F146`. A star then appears blurred or twice, and its measured brightness drops by **0.5 to 4 mag** in that filter. No flag in the catalogs marks this, and it cannot be corrected by shifting the whole skycell.

[![Verified area of the cluster mosaics and the flux lost in misaligned zones](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig14_coadd_integrity.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@5f2b98d/roman/orion_m42/outputs/figures/fig14_coadd_integrity.svg)

*Left: area with verified photometry, and the 142 dropouts. Right: flux lost in each zone. A zone is an area covered by one fixed set of input images. Zones with a single input agree with each other; zones that combine two or three lose up to 4.3 mag.*

Verified fraction of each skycell by filter:

| Skycell | `F062` | `F106` | `F146` | `F158` | `F213` | Verified area (arcmin²) | Dropouts verified / all |
|---|---:|---:|---:|---:|---:|---:|---:|
| `083m06x39y56` | 0.52 | 0.99 | 0.16 | 0.57 | 0.99 | 7.9 | 18 / 35 |
| `083m06x39y57` | 1.00 | 1.00 | 0.56 | 0.56 | 1.00 | 11.9 | 9 / 27 |
| `083m06x40y56` | 0.71 | 0.71 | 0.34 | 0.54 | 0.54 | 11.3 | 16 / 21 |
| `083m06x40y57` | 0.31 | 0.68 | 0.23 | 0.68 | 0.78 | 4.6 | 1 / 4 |
| `083m06x41y56` | 0.00 | 0.00 | 0.00 | 0.00 | 0.00 | 0.0 | 0 / 19 |
| `083m06x41y57` | 0.22 | 0.00 | 0.22 | 0.12 | 0.22 | 0.0 | 0 / 36 |
| **Cluster field** | | | | | | **33.9 of 119** | **44 / 142** |
| Control field (mean) | 0.83 | 0.94 | 0.95 | 0.93 | 0.94 | 130.6 of 164 | |

The area counts where `F062`, `F106`, `F158`, and `F213` are all verified. Some of the rest could not be tested because it contains too few stars.

[![Cutouts of misaligned and intact stars](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig15_misalignment_cutout_gallery.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@5f2b98d/roman/orion_m42/outputs/figures/fig15_misalignment_cutout_gallery.svg)

*Examples, 3.4″ wide. First two rows: stars in misaligned zones. Third row: the known brown dwarf #775 in a verified zone.*

**How to check other Roman mosaics:**
1. Read the `context` array of the coadd. It shows which input images contribute to each pixel.
2. Compare the photometry of stars in zones with one input and with several inputs. Zones with one input cannot be misaligned internally.
3. Look for second images of stars in the autocorrelation of the mosaic.
4. Use zones with one input, or the Level 2 images, where the test fails.

## 2. Alignment Between Filters

Apart from the problem above, the filters are offset from each other by 0.05″ to 0.35″, with jumps between detectors. `F062` agrees with *Gaia* DR3; we tied the other filters to it with local shifts measured from bright stars.

To test this, we withheld a fifth of the stars from every fit and looked for them at the predicted positions:

| | `F106` | `F146` | `F158` | `F213` |
|---|---:|---:|---:|---:|
| Verified zones: found / median residual | 99% / 22 mas | 70% / 23 mas | 96% / 29 mas | 99% / 23 mas |
| Other zones | 98% / 37 mas | 62% / 50 mas | 92% / 39 mas | 26% / 43 mas |
| Control field | 100% / 5 mas | 100% / 4 mas | 99% / 4 mas | 94% / 4 mas |

[![Footprint and alignment of the filters](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig01_footprint_and_astrometry_qa.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/orion_m42/outputs/figures/fig01_footprint_and_astrometry_qa.svg)

## 3. Brightness Calibration

We compared Roman magnitudes in the uncrowded control field with 2MASS, VISION, UKIDSS, VHS, and Pan-STARRS, using synthetic photometry for the differences between the filters. Roman catalog magnitudes are too faint:

| | `F062` | `F106` | `F146` | `F158` | `F213` |
|---|---:|---:|---:|---:|---:|
| Offset (mag) | 0.26 | 0.37 | 0.42 | 0.33 | 0.33 |
| Spread between reference catalogs | 0.02 | 0.02 | 0.03 | 0.03 | 0.03 |
| Part due to our aperture correction | 0.06 | 0.11 | 0.13 | 0.11 | 0.11 |
| Offset of `RomanCAL 1.2.0` itself | 0.20 | 0.26 | 0.29 | 0.22 | 0.21 |

- The offsets nearly cancel in the near-infrared colors: +0.04 mag in `F106 − F158` and +0.01 mag in `F158 − F213`, each ± 0.04.
- In the cluster field the colors are less certain, by 0.1 to 0.2 mag.
- The first version quoted 0.45 to 0.67 mag. It interpolated between ground-based filters and used stars in misaligned zones.

[![Zero points and isochrones](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig16_zero_points_isochrones.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@5f2b98d/roman/orion_m42/outputs/figures/fig16_zero_points_isochrones.svg)

## 4. Depth

Nebular light limits the depth. The 3σ limit for point sources in `F213` is 20.5 to 21.1 AB near the Trapezium and 24.7 to 25.2 in the outskirts, compared with 25.9 in the control field.

[![Depth of the cluster field](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig02_photometric_depth_and_qa.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/orion_m42/outputs/figures/fig02_photometric_depth_and_qa.svg)

## 5. Diffraction Spikes and Filaments

Bright stars produce spikes that source finders mistake for stars. We compare the brightness in six pairs of opposite 30° wedges around each source with its core and reject sources with a bright ridge. This removes 2,930 of 6,227 entries.

- It wrongly rejects 1.6% of injected stars.
- It lets at most 1% of injected ridges pass if they are at least 2.5 pixels wide, but 7 to 34% of ridges that are narrower than a star (1.5 pixels).
- A stricter version of the test rejects none of the 44 verified dropouts.

## 6. Do Not Use `F146` as a Water-Band Filter

`F146` covers 0.9 to 2.0 µm and contains the 1.4 µm water band. We had used it to look for water absorption. Synthetic photometry shows that the index changes by less than 0.05 mag between K dwarfs and L7 dwarfs, and its correction for dust varies by more than a factor of two. All 18 sources that the first version selected this way lie in misaligned zones.

---

**More:** [Overview](Orion-M42-Roman-First-Images-Overview) · [Dropout Catalog](Orion-M42-Dropout-Catalog) · [Manuscript and Reviews](Orion-M42-Manuscript-and-Valency-Review)
