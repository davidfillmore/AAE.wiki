# Amateur Astronomy Explorations (`AAE`) Wiki

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25174034.svg)](https://doi.org/10.5281/zenodo.25174034)

Welcome to the illustrated atlas and technical notes for **Amateur Astronomy Explorations ([davidfillmore/AAE](https://github.com/davidfillmore/AAE))** — an open-science repository of reproducible astrophysics analyses, catalogs, and cutout atlases built from public space-telescope data.

---

## Featured Release — Orion Nebula (`M42` / Roman Space Telescope `PID 1083`)

Analyzed from the **Nancy Grace Roman Space Telescope** Wide Field Instrument (WFI) First Images public commissioning data (`PID 1083`, PI: C. Hedges, observed 8 Oct 2026, released 7 Dec 2026, `RomanCAL 1.2.0`) across a contiguous `13.39′ × 9.00′` core grid (`F062, F106, F146, F158, F213`) anchored to **Gaia DR3** (`31.4 mas` median separation; `27–34 mas` vs. **JWST/NIRCam** Luhman 2024).

![Honaker+2026 First In-Flight Benchmark & Orion M42 Substellar H-R Diagram](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig11_honaker26_spectral_typing.png)

### Quick Highlights
- **107 Brand-New Roman-Only Substellar Candidates** (`72` outside JWST's NIRCam mosaic, `35` inside) with zero counterparts in 10 VizieR Orion catalogs (`JWST`, `VLT/HAWK-I`, `VISION VISTA`, `COUP`, `HST`, `Spitzer`, `MLLA`, `HC2000`) or `4,022` SIMBAD objects → **[Browse Full Ranked Catalog](Orion-M42-Substellar-Candidate-Catalog)** | **[Download CSV](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/tables/orion_m42_new_roman_substellar_catalog_107.csv)**
- **54 Visually Vetted `Tier1_Gold` Planetary-Mass Point Sources (`F213 = 20.93–23.88 AB`, $\sim 2\text{--}12\,M_{\rm Jup}$):** `27 / 30` 3-band young `L0–L6` PMOs + `27 / 30` ultra-red `F106`-dropout PMOs audited across 7-column cutouts, plus newly resolved `0.92″` (`369 AU`) wide companion candidate `#1183` north of `[H97b] 20443` → **[Inspect All 60 Visual Cutouts](Orion-M42-Visual-Vetting-Galleries)**
- **First In-Flight Benchmark of Honaker et al. (Dec 4, 2026; `arXiv:2612.08216`):** In-flight Roman `F158 − F213` on `12` disk-free `JWST/NIRSpec` ONC brown dwarfs matches Honaker+2026's young polynomial to **`+0.08 ± 0.10 mag`** (HAWK-I ZP-anchored), matching their `0.11 mag` synthetic RMS → **[Read Benchmark & Dec 2026 Literature Audit](Orion-M42-Honaker-2026-In-Flight-Benchmark)**
- **`RomanCAL 1.2.0` Commissioning QA & Zero-Point Audit:** Piecewise inter-band WCS warp, `150×` 6-pair diffraction-spike veto, bright-core `outlier_detection` clipping, and systematic `+0.45 to +0.67 mag` AB zero-point audit vs. HAWK-I, VISTA, and JWST → **[Read Commissioning Reference](Orion-M42-Commissioning-QA-and-Zero-Point-Audit)**
- **Trapezium Radiative Feedback & Dust Grain Growth:** Common-depth NIR disk fraction drops from **`33.6%`** ($r \ge 0.35\text{ pc}$) to **`9.1%`** ($r < 0.20\text{ pc}$, $p = 0.0016$), `14` proplyds recovered (`[OW94] 180-331`, `112-152`, etc.), and optical-to-NIR reddening measures **$R_V = 5.39$** (`6.0σ` flatter than diffuse Milky Way dust) → **[Read Full Science Overview](Orion-M42-Roman-First-Images-Overview)**

---

## Navigation

| Wiki Page | Contents |
|---|---|
| **[Orion M42 Overview](Orion-M42-Roman-First-Images-Overview)** | Trapezium photoevaporation, proplyds, Orion Bar PDR, $R_V = 5.39$ grain growth, NICER 2D extinction map |
| **[Commissioning QA & Zero-Point Audit](Orion-M42-Commissioning-QA-and-Zero-Point-Audit)** | `RomanCAL 1.2.0` astrometry, spike veto, core holes, and `+0.45–0.67 mag` AB zero-point audit |
| **[Honaker+2026 In-Flight Benchmark](Orion-M42-Honaker-2026-In-Flight-Benchmark)** | First in-flight Roman substellar polynomial validation, Dec 2026 arXiv landscape, wide pair `#262 + #1183` |
| **[107-Candidate Substellar Catalog](Orion-M42-Substellar-Candidate-Catalog)** | Complete ranked catalog (`Roman-ONC` designations, RA/Dec, magnitudes, SpT, FWHM/e, vetting grades & notes) |
| **[60-Candidate Visual Vetting Galleries](Orion-M42-Visual-Vetting-Galleries)** | All six 10-row × 7-column cutout atlases (`fig12a–c`, `fig13a–c`) plus JWST & wide-pair comparison galleries |
