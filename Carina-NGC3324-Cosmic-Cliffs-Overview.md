# Carina Nebula Complex / NGC 3324 ("Cosmic Cliffs") — Roman 8-Band Overview (`PID 1059`)

**Target:** NGC 3324 / Gum 31 H II Cavity & "Cosmic Cliffs" Ionization Rim ($`d = 2.35\text{ kpc}`$, $`DM = 11.86\text{ mag}`$)  
**Dataset:** Nancy Grace Roman Space Telescope WFI Commissioning Program **`PID 1059`** (`CAR 169.1: Mosaics and Dithers - BOXGAP6`, PI: J. Schlieder; observed 23 Oct 2026, released 7 Dec 2026, `RomanCAL 1.2.0`, `roman_wfi_photom_0098.asdf`)  
**Coverage:** Contiguous `2×2` core skycell grid (`160m57x55y30, x55y31, x56y30, x56y31`; `9.08′ × 9.08′` $`\approx 6.2 \times 6.2\text{ pc}`$, 100% pixel fill) across **all 8 Roman WFI imaging filters** (`F062, F087, F106, F129, F146, F158, F184, F213` = `0.62–2.13 µm`) — **`92,620` unique `F213`-anchored sources** (`47,927` clean point sources, `10,004` detected across all 8 bands) locked to Gaia DR3 at **`7.9–18.6 mas`**.

[![Roman 8-Band RGB Mosaic of NGC 3324 / Cosmic Cliffs, Astrometry & Gaia Kinematic Cluster](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig01_carina_footprint_and_astrometry_qa.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig01_carina_footprint_and_astrometry_qa.svg)

---

## 1. First Full 7-Band Roman Optical-to-NIR Dust Extinction Law (`0.62–2.13 µm`) & `15″` NICER Map

Using `36,856` clean, disk-free stars across all 7 narrow/medium WFI bands (`F062`–`F213`, plus `F146` wide cross-check), we measure all six adjacent color-excess ratios relative to `E(F129 − F213)` with internal NIR closure `(129−158) + (158−184) + (184−213) = 1.0099` (ideal `1.0000`):

| Color-Excess Ratio | $`N_{\rm stars}`$ | Roman `PID 1059` | G23 ($`R_V=3.1`$) | G23 ($`R_V=4.0`$) | G23 ($`R_V=5.0`$) |
|---|---:|---:|---:|---:|---:|
| $`E(F062-F087)\,/\,E(F129-F213)`$ | 7,468 | **1.790 ± 0.033** | 1.839 | 1.454 | 1.238 |
| $`E(F087-F106)\,/\,E(F129-F213)`$ | 18,597 | **1.040 ± 0.006** | 1.011 | 0.859 | 0.776 |
| $`E(F106-F129)\,/\,E(F129-F213)`$ | 27,072 | **0.735 ± 0.005** | 0.675 | 0.653 | 0.642 |
| $`E(F129-F158)\,/\,E(F129-F213)`$ | 31,346 | **0.554 ± 0.005** | 0.491 | 0.487 | 0.485 |
| $`E(F158-F184)\,/\,E(F129-F213)`$ | 30,725 | **0.251 ± 0.005** | 0.292 | 0.292 | 0.292 |
| $`E(F184-F213)\,/\,E(F129-F213)`$ | 30,920 | **0.205 ± 0.005** | 0.216 | 0.221 | 0.224 |

- **Global 7-Band Fit:** Gordon et al. (2023; `G23`) yields **$`R_V = 3.05 \pm 0.21`$** (68% CI `[2.88, 3.30]`) with a steep NIR power-law index **$`\alpha = 1.90`$** ($`A_\lambda \propto \lambda^{-1.90}`$ across `1.06–2.13 µm`), matching modern Galactic-plane curves (Wang & Chen 2019; Decleir et al. 2022).
- **Zero-Dilution Spatial Test (`>95%` `F062`-Complete):** Grouping bright stars (`16.5 < F213 < 19.2`, `N = 3,223`) purely by spatial NICER $`A_V`$ eliminates both optical Malmquist truncation and cavity regression dilution, yielding `E(F062 − F087) / E(F129 − F213) = 1.802` across the Cosmic Cliffs wall (`A_V = 5.2–13.0 mag`) — matching standard Milky Way $`R_V \approx 3.1`$ dust (`1.73`) and ruling out central-Carina (`Tr 14/16`) anomalous $`R_V = 4.2\text{–}5.0`$ dust (`1.33–1.19`) by `>6σ`.
- **Adaptive `15″` Multi-Band NICER Map (`36,522` Probes):** Resolves the razor-sharp Cosmic Cliffs dust cliff jumping from `A_V ≈ 3.9–4.5 mag` inside Gum 31 to **`A_V = 20–28.6 mag`** in the compressed North Rim and Southern Ridges (`M_gas ≈ 3,511 M_sun` total cloud gas mass; `1,849 M_sun` at $`A_V \ge 10\text{ mag}`$).

[![First 7-Band Roman Dust Extinction Law, Zero-Dilution Spatial Test & 15-arcsec NICER Map](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig03_carina_8band_extinction_law_and_nicer.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig03_carina_8band_extinction_law_and_nicer.svg)

---

## 2. Triple-Telescope Triggered Star Formation & Sequential Age Stratification

After eliminating the `RomanCAL 1.2.0` `Background2D` dark-pillar `F184` artifact via direct local-annulus L3 photometry ([Commissioning QA & Background2D Audit](Carina-NGC3324-Commissioning-QA-and-Background2D-Audit)), our **`239` L3-verified YSOs** (`146` Class II disk + `93` Class I embedded; `99.2%` not in SIMBAD, `70.3%` undetected by VLT/HAWK-I) reveal a sharp triggered star-formation peak directly behind the $`A_V = 6.5\text{ mag}`$ ionization front (`d_front = 0.00` to `+0.90 pc`):

| Physical Zone | Area ($`\text{pc}^2`$) | Med $`A_V`$ | $`\Sigma_{\rm YSO}`$ ($`F213\le 22`$, $`\text{pc}^{-2}`$) | $`f_{\rm YSO}`$ (%) | Class I $`\Sigma_{\rm I}`$ ($`\text{pc}^{-2}`$) | Gaia Members ($`\text{pc}^{-2}`$) |
|---|---:|---:|---:|---:|---:|---:|
| **Gum 31 Ionized Cavity** ($`d < -0.45\text{ pc}`$) | 10.39 | 5.0 | 3.56 ± 0.59 | 0.51% | 0.67 ± 0.25 | **31.75** |
| **Compressed Cosmic Cliffs Rim** ($`-0.45 \le d < +0.90\text{ pc}`$) | 12.54 | 7.8 | **6.78 ± 0.74** | **1.28%** | **4.31 ± 0.59** | 11.40 |
| *— Peak Compressed Shell* ($`0.00 \le d < +0.45\text{ pc}`$) | *4.55* | *9.4* | ***8.79 ± 1.39*** | ***1.96%*** | ***6.37 ± 1.18*** | *5.28* |
| **Deep Undisturbed Cloud** ($`d \ge +0.90\text{ pc}`$) | 16.05 | 8.6 | 1.37 ± 0.29 | 0.24% | 0.87 ± 0.23 | 5.98 |

Cross-matching against **Kuhn et al. (2021) Spitzer `SPICY`** (`43` core YSOs) and **Reiter et al. (2022; `arXiv:2210.01101`) JWST Cosmic Cliffs outflows** (`24` MHOs in core) confirms a **strictly monotonic 6-stage evolutionary sequence** across five observatories:

1. **Chandra X-Ray Young Stars** (`N = 110`): median $`d_{\rm front} = -1.64\text{ pc}`$
2. **Spitzer `SPICY` Class II Disks** (`N = 26`): median $`d_{\rm front} = -1.49\text{ pc}`$
3. **Gaia DR3 NGC 3324 Kinematic Members** (`N = 569`): median $`d_{\rm front} = -0.70\text{ pc}`$
4. **Spitzer `SPICY` Flat-Spectrum** (`N = 11`) / **Roman L3 Class II** (`N = 146`): median $`d_{\rm front} = -0.19\text{ pc}`$ / **`-0.02 pc`** ($`p = 1.0 \times 10^{-6}`$ vs. Gaia)
5. **JWST `Reiter+22` MHO Outflows** (`N = 24`) / **Spitzer `SPICY` Class I** (`N = 5`): median $`d_{\rm front} = +0.07\text{ pc}`$ / `+0.13 pc`
6. **Roman L3 Deeply Embedded Class I** (`N = 93`): median $`d_{\rm front} = +0.45\text{ pc}`$ ($`p = 2.3 \times 10^{-15}`$ vs. Gaia; $`p = 2.9 \times 10^{-3}`$ vs. Class II).

[![Triggered Star Formation & Sequential Age Stratification Across Cosmic Cliffs](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig05_carina_triggered_star_formation.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig05_carina_triggered_star_formation.svg)

---

## 3. December 2026 arXiv Literature Context

As of **December 13, 2026**, the only arXiv preprint referencing Roman's December 7, 2026 Carina / NGC 3324 First Images release is Meier, Rizzo & Morgan (`arXiv:2612.13605v1`, 2026-12-08, cloud visualization *Pixel Clarity*); no prior paper reports an 8-band photometric census, 7-band dust extinction law, triggered star-formation profile, or vetted protostar catalog from `PID 1059`. See the full [Literature Tracker](https://github.com/davidfillmore/AAE/blob/main/roman/carina_ngc3324/LITERATURE.md).

**Continue Exploring:**
- [Commissioning QA & Background2D Dark-Pillar Audit](Carina-NGC3324-Commissioning-QA-and-Background2D-Audit)
- [29-Source Master Discovery Catalog](Carina-NGC3324-Master-Discovery-Catalog)
- [Outflow Close-Ups & Visual Cutout Vetting Galleries](Carina-NGC3324-Visual-Vetting-Galleries)
