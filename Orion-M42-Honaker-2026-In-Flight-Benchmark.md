# Orion Nebula (`M42` / `PID 1083`) — First In-Flight Benchmark of Honaker et al. (2026) & Dec 2026 Literature Audit

> **Key Reference:** Honaker, E., Gizis, J., Rothermich, A. et al. (Dec 4, 2026), *Empirical Color–Spectral Type Relations for M, L, and T Dwarfs in Roman WFI Filters*, [`arXiv:2612.08216`](https://arxiv.org/abs/2612.08216) (Table `tab:polyfits`).  
> **Code & Full Tracker:** [`astro_models.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/astro_models.py) · [`06_honaker26_spectral_typing.py`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/06_honaker26_spectral_typing.py) · [`LITERATURE.md`](https://github.com/davidfillmore/AAE/blob/main/roman/orion_m42/LITERATURE.md)

---

## 1. December 2026 Literature Status (Checked Dec 13, 2026)
Six days after the December 7, 2026 public release of Roman's First Images:
- **Zero** arXiv preprints, RNAAS notes, or ATels have yet announced Roman `PID 1083` Orion substellar catalogs or proplyd extractions.
- **`arXiv:2612.13605`** (Dec 8, 2026; Meier et al., *Pixel Clarity*) demonstrated cloud visualization on the Dec 7 Roman mosaics.
- **`arXiv:2612.08216`** (Dec 4, 2026; Honaker, Gizis & Rothermich et al.) published synthetic Roman WFI AB color–spectral type polynomials (`F106, F129, F158, F213`) for young (`M7–L6`), field (`M0–T9`), and subdwarf brown dwarfs, explicitly noting that in-flight Roman validation was not yet possible at submission.
- **7-paper "Storms are Brewing in Orion" JWST GO 8155 series** (Dec 8–10, 2026; `arXiv:2612.13870, 13871, 13874, 13876, 13877, 15026, 17150`) reported ONC substellar variability down to `2.9 M_Jup`, candidate transiting exomoons around `~8.5 M_Jup` `STORM 58`, and EUV photoevaporation around $`\theta^1`$ Ori C.

---

## 2. Full-Catalog Validation Against JWST & 10 VizieR Orion Catalogs
Cross-matching our `3,261`-star clean Roman catalog against Luhman (2024, `J/AJ/168/230`) and Luhman et al. (2024, `J/ApJ/975/162`) confirms sub-pixel astrometry and deep substellar sensitivity:
- **Known JWST Substellar ONC Members (`table_1`):** **`74 / 79` (`93.7%`)** recovered at **`33.8 mas`** median separation.
- **JWST/NIRCam Substellar Candidates (`table_2`):** **`170 / 242` (`70.2%`)** recovered at **`26.9 mas`** median separation.
- **JuMBO Components (`table_3`):** **`57 / 64` (`89.1%`)** recovered at **`29.2 mas`** median separation.
- **JWST/NIRSpec Confirmed Brown Dwarfs:** **`15 / 22` (`68.2%`)** recovered at **`29.4 mas`** median separation.

[![Literature and JWST Cross-Match Validation](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig09_literature_crossmatch_validation.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig09_literature_crossmatch_validation.svg)

---

## 3. First In-Flight Benchmark of Honaker et al. (2026) Roman Polynomials
Using `22` clean, disk-free spectroscopically typed ONC brown dwarfs (`12` `JWST/NIRSpec` stars with exact spectroscopic $`A_K`$ matched at `14–36 mas`, plus `10` `Luhman24` Table 1 brown dwarfs within `70 mas` whose JWST `F115W − F162M` color calibrates $`A_K`$ to `0.090 mag` RMS):

| Benchmark Sample | Roman Color | Native `RomanCAL 1.2` Offset ± MAD | HAWK-I ZP-Anchored Offset ± MAD | Honaker+2026 Synthetic RMS |
|---|---|---:|---:|---:|
| **`JWST/NIRSpec` (`N = 12`, exact $`A_K`$)** | **`F158 − F213`** | `+0.189 ± 0.104 mag` | **`+0.081 ± 0.104 mag`** | **`0.112 mag`** |
| **`JWST/NIRSpec` (`N = 12`, exact $`A_K`$)** | `F106 − F158` | `+0.077 ± 0.348 mag` | `+0.214 ± 0.348 mag` | `0.170 mag` |
| **`JWST/NIRSpec` (`N = 12`, exact $`A_K`$)** | `F106 − F213` | `+0.316 ± 0.274 mag` | — | `0.262 mag` |
| **Combined Clean ONC (`N = 22`)** | **`F158 − F213`** | `+0.140 ± 0.203 mag` | **`+0.032 ± 0.203 mag`** | **`0.112 mag`** |

**Result:** In-flight Roman `F158 − F213` tracks Honaker+2026's young polynomial slope tightly, with **`MAD = 0.104 mag`** matching Honaker+2026's published synthetic scatter (`0.112 mag`) to `0.008 mag`, and zero systematic bias (`+0.03` to `+0.08 mag`, $`<1\sigma`$) once anchored to VLT/HAWK-I!

[![First In-Flight Benchmark of Honaker+2026 and Substellar H-R Diagram](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig11_honaker26_spectral_typing.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig11_honaker26_spectral_typing.svg)

---

## 4. Photometric Spectral Typing of All 142 Tier B Candidates (`107` Brand-New)
Jointly fitting `(SptN, A_V)` against Honaker+2026 Young (`M6.5–L6.5`) and Field T-dwarf (`L9–T8`) tracks with our independent Phase 3 NICER 2D cloud extinction prior (`median A_V,cloud = 6.88 mag`, `median fitted A_V = 3.1 mag`) partitions all `142` Tier B candidates cleanly:

| Honaker+2026 Class | All 142 | **New Roman-Only (107)** | New Outside JWST (72) | New Inside JWST (35) |
|---|---:|---:|---:|---:|
| **`Young_L0_L6_PMO`** | 39 | **30** (`27` Gold, `1` Silver, `2` Caution) | 18 | 12 |
| **`F106_Dropout_Red_PMO`** | 31 | **30** (`27` Gold, `1` Silver, `2` Caution) | 18 | 12 |
| **`Young_M7_M9_BD`** | 33 | **20** (includes wide comp. `#1183`) | 13 | 7 |
| **`T_PMO_or_CompactGal`** | 25 | **19** | 15 | 4 |
| **`Embedded_YSO_or_RedBG`** | 14 | **8** | 8 | 0 |

### Spotlight: Newly Resolved `0.92″` (`369 AU`) Wide Companion `#1183` (`Roman-ONC J053534.93-052716.1`)
- **Primary (`#262` = `[H97b] 20443`):** `F213 = 18.97`, `F106 − F158 = 0.754`, `F158 − F213 = 0.334`, `A_V,NICER = 2.94`.
- **Companion (`#1183`, `0.92″` due North; uncataloged in HST/ACS, VLT/HAWK-I, and VISION):** `F213 = 22.29` (`ΔF213 = +3.32 mag`), `F106 − F158 = 0.891`, `F158 − F213 = 0.314`, `M_F213,0 = 13.65` native (`13.20` ZP-cal).
- **Physical Interpretation:** Because its NIR colors closely resemble its host despite being `3.32 mag` fainter, Honaker+2026 typing yields **`L1.3`** if foreground/low-$`A_V`$ ($`A_V \approx 0`$) vs. **`M7.3`** at host extinction ($`A_V \approx 2.94`$) — framing three testable hypotheses: (a) a `~5–8 M_Jup` `L1–L2` wide companion if low-$`A_V`$, (b) an edge-on disk / scattered-light `M7–M8` brown dwarf at host extinction, or (c) a chance-aligned background M dwarf requiring proper motion or spectroscopy (300 Monte Carlo jitter trials predict `1.01 ± 1.02` chance pairs in our footprint, $`p = 0.62`$).
