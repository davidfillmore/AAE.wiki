# Orion Nebula (`M42` / Roman `PID 1083`) — Overview: Trapezium Feedback, Dust Grain Growth & Substellar Hunt

> **Dataset:** Nancy Grace Roman Space Telescope WFI First Images Commissioning Data (`PID 1083`, PI: C. Hedges, 8 Oct 2026, `RomanCAL 1.2.0`) — 3×2 contiguous core skycell grid (`083m06x39..41, y56..57`; `13.39′ × 9.00′`, `~1.56 × 1.05 pc` at $`d = 400\text{ pc}`$) in `F062, F106, F146, F158, F213`, anchored to **Gaia DR3**.  
> **Code & Tables:** [`davidfillmore/AAE/roman/orion_m42`](https://github.com/davidfillmore/AAE/tree/main/roman/orion_m42)

---

## 1. Trapezium Radiative Feedback, Inner Disk Destruction & Proplyds

Using `618` clean spike- and core-hole-vetoed 3-band NIR stars (`F106, F158, F213`), **`124` (`20.1%`)** show near-IR $`K`$-band (`F213`) circumstellar disk excess rightward of the Orion $`R_V = 5.5`$ reddening vector.

[![Orion M42 Optical/NIR CMDs and YSO Color-Color Diagram](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig03_cmds_and_nir_ccd.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig03_cmds_and_nir_ccd.svg)

To eliminate radial sensitivity bias caused by the bright Trapezium nebulosity, we imposed a **common-depth control (`F213 ≤ 19.2 AB`, `N = 272`)** reachable everywhere in the core:
- **Inner Trapezium ($`r < 0.20\text{ pc}`$):** **`9.1%`** disk excess (`4 / 44`; bright control `F213 ≤ 18.0`: **`10.3%`**, `4 / 39`).
- **Outer ONC ($`r \ge 0.35\text{ pc}`$, shielded beyond Orion Bar / Dark Bay):** **`33.6%`** disk excess (`46 / 137`; bright control `F213 ≤ 18.0`: **`32.1%`**, `26 / 81`).
- **Statistical Significance:** Fisher exact test **`p = 0.0016`** (`3.2σ`); continuous Spearman rank correlation of projected radius `r_trap_pc` vs. `delta_ir_55`: **`ρ = +0.276, p = 3.9 × 10⁻⁶`** (`4.6σ`), directly tracking external FUV/EUV photoevaporation of protoplanetary disks around $`\theta^1`$ Ori C.
- **Orion Bar PDR Ionization Cliff:** Along PA `120°–165°` SE of $`\theta^1`$ Ori C, nebular `F062` (`Hα`), `F106`, and `F213` crest sharply at `r = 0.20–0.24 pc` before plunging an order of magnitude into the shielded molecular wall.

[![Trapezium Radiative Feedback and Orion Bar PDR](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig04_trapezium_feedback.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig04_trapezium_feedback.svg)

### Vetted Proplyds Recovered
Our automated morphological + color-excess proplyd search within `0.38 pc` of $`\theta^1`$ Ori C recovered **`14`** compact ionized/disk candidates, directly reproducing classic HST/O'Dell & Wen cometary teardrops whose ionization tails point away from $`\theta^1`$ Ori C:
- **`#1399`** (`r = 0.05 pc`, Row 1) = **`[OW94] 180-331`** (`Ricci+08` Type `i` ionized proplyd)
- **`#230`** (`r = 0.23 pc`, Row 7) = **`[OW94] 112-152`** (sweeping bow-shock teardrop)
- **`#778`** = `Ricci 177-541`, **`#480`** = `Ricci 255-512`, **`#448`** = `Ricci 046-245`, **`#603`** = `[L2024] ONC J083.77943-05.38514`, **`#752`** = `COUP 562`, **`#433`** = `[FRM2016] 239`, plus uncataloged compact ionized candidate **`#376`** (`r = 0.31 pc`, `F213 = 18.0`).

[![Vetted Proplyd Cutout Gallery](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig05_proplyd_cutout_gallery.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig05_proplyd_cutout_gallery.svg)

---

## 2. Independent Roman Detection of Orion Dust Grain Growth ($`R_V = 5.39`$) & 2D NICER Extinction Map

Across `95` clean disk-free stars outside the Hα-contaminated inner cavity ($`r \ge 0.30\text{ pc}`$), Roman's optical-to-NIR reddening slope `E(F062 − F106) / E(F106 − F213)` is **`1.181 ± 0.094`**, giving **$`R_V = 5.39`$** under Gordon et al. (2023) — within `0.13σ` of Orion's classic $`R_V = 5.5`$ (`1.169`) and **`6.0σ` flatter than standard diffuse Milky Way ISM dust ($`R_V = 3.1`$, `1.749`)**!

An adaptive **NICER 2D extinction map** built from `1,529` disk-free stellar tracers (`median FWHM ≈ 49″`) anti-correlates cleanly with `F062` ionized gas:
- **Trapezium blister cavity (`083m06x40y57`):** `median A_V = 5.9 mag` (`~2 mag` in front of the Orion Bar, jumping to `7–9.5 mag` behind `r = 0.24 pc`, and up to `43 mag` toward embedded OMC-1 / BN-KL stars).
- **Dark Bay / Main Chasm (`083m06x39y57`):** **`median A_V = 12.6 mag`**, **`P90 = 22.4 mag`**, **`map peak = 23.3 mag`**.
- **Western Outskirts (`083m06x41y56`):** `median A_V = 4.7 mag` (`P90 = 11.4 mag`).

[![Orion M42 NICER 2D Extinction Map and Rv=5.39 Grain Growth Measurement](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig06_nicer_extinction_and_rv.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig06_nicer_extinction_and_rv.svg)

---

## 3. Deep Substellar & Planetary-Mass Hunt

Searching our `3,261` spike-vetoed clean stars for strictly point-like `F062` optical dropouts (`SNR ≥ 10` in both `F158` and `F213`, `< 3σ` in `F062`) yields **`142` Tier B substellar candidates** down to **`F213 = 23.94 AB`** ($`\sim 2\text{–}13\,M_{\rm Jup}`$ at 400 pc). Cross-matching against 10 VizieR Orion catalogs (`JWST`, `VLT/HAWK-I`, `VISION VISTA`, `HST`, `COUP`, `Spitzer`, `MLLA`, `HC2000`) and `4,022` SIMBAD objects isolates **`107` brand-new Roman-only candidates** (`72` outside JWST's footprint, `35` inside).

[![Orion M42 Substellar Hunt and Wide-Pair Test](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig07_substellar_hunt_and_pairs.svg)](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig07_substellar_hunt_and_pairs.svg)

- **Next:** [Commissioning QA & Zero-Point Audit](Orion-M42-Commissioning-QA-and-Zero-Point-Audit) · [Honaker+2026 Benchmark](Orion-M42-Honaker-2026-In-Flight-Benchmark) · **[107-Candidate Substellar Catalog](Orion-M42-Substellar-Candidate-Catalog)** · **[60-Candidate Visual Galleries](Orion-M42-Visual-Vetting-Galleries)**
