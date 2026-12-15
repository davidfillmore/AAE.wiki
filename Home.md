# Astronomy and Astrophysics Explorer (`AAE`) Wiki

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25174034.svg)](https://doi.org/10.5281/zenodo.25174034)

Welcome to the illustrated atlas and technical notes for **Astronomy and Astrophysics Explorer ([davidfillmore/AAE](https://github.com/davidfillmore/AAE))** — an open-science repository of reproducible astrophysics analyses, catalogs, and cutout atlases built from public space-telescope data.

> **New to observational astrophysics or want the complete math behind our methods?** Start with our five-part **[Astrophysics & Observational Methods Tutorial Series](Astrophysics-Tutorial-Index)** — progressing from intuitive amateur concepts through worked Roman Space Telescope examples to complete undergraduate derivations with original vector diagrams.

---

## Study #2 — Carina Nebula Complex / NGC 3324 ("Cosmic Cliffs", Roman `PID 1059`)

Analyzed from the **Nancy Grace Roman Space Telescope** Wide Field Instrument (WFI) 8-band First Images commissioning dataset (`PID 1059`, PI: J. Schlieder, observed 23 Oct 2026, released 7 Dec 2026, `RomanCAL 1.2.0` / `photom_0098`) across a 100%-filled `9.08′ × 9.08′` (`6.2 × 6.2 pc`) core grid spanning **all 8 WFI imaging filters** (`F062`–`F213`, `0.62–2.13 µm`; `92,620` unique sources locked to Gaia DR3 at **`7.9–18.6 mas`**).

[![Carina / NGC 3324 Triggered Star Formation & Sequential Age Stratification](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig05_carina_triggered_star_formation.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/carina_ngc3324/outputs/figures/fig05_carina_triggered_star_formation.svg)

### Quick Highlights
- **First 7-Band Roman Optical-to-NIR Extinction Law (`0.62–2.13 µm`) & `15″` NICER Map:** Global Gordon+2023 fit yields **$`R_V = 3.05 \pm 0.21`$** (NIR $`A_\lambda \propto \lambda^{-1.90}`$), confirmed via a `>95%`-complete zero-dilution spatial NICER test (`slope = 1.802`, ruling out central-Carina `Tr 14/16` anomalous `R_V = 4.2–5.0` dust by `>6σ`). The `15.3″` NICER map peaks at `A_V = 28.6 mag` (`~3,511 M_sun` cloud gas mass) → **[Read Overview](Carina-NGC3324-Cosmic-Cliffs-Overview)**
- **Critical `RomanCAL 1.2.0` PDR Discovery (`Background2D` Dark-Pillar `F184` Bias):** Coarse `Background2D` over-subtraction of bright `Paα` PDR emission onto opaque `A_V = 18–28 mag` silhouette pillars created `92.5%` (`185 / 200`) false positives in naive L4 Tier-2 selections (`+0.482 → -0.003 mag`), cleanly fixed by tight local-annulus L3 photometry (`2×` tighter `Q_H18K` precision) → **[Read Commissioning & Background2D Audit](Carina-NGC3324-Commissioning-QA-and-Background2D-Audit)**
- **Triple-Telescope Confirmation of Triggered Star Formation:** `239` L3-verified YSOs (`146` Class II + `93` Class I) show a **`5.0–6.4×` Class I overdensity** directly behind the Cosmic Cliffs rim (`0.00` to `+0.90 pc`), tracing a 6-stage evolutionary sequence across Chandra (`-1.64 pc`), Spitzer `SPICY` (`-1.49 / -0.19 / +0.13 pc`), Gaia (`-0.70 pc`), JWST `Reiter+22` MHO outflows (`+0.07 pc`), and Roman Class II / I (`-0.02 / +0.45 pc`, $`p = 2.3 \times 10^{-15}`$).
- **29 Visually Vetted Flagship Discoveries (`29 / 30 PASS`, `0` in SIMBAD/SPICY, `26 / 29` Undetected by VLT/HAWK-I):** `16` embedded Class I protostars (incl. rim binary `CAR-CI-03` & RDI globulette `CAR-CI-14`), `4` JWST MHO outflow hosts/orphan-outflow candidates (`CAR-OUT-01`/`MHO 1650`, `CAR-OUT-04`/`MHO 1654`), and `9` optical-dropout substellar disk YSOs → **[Browse Master Catalog](Carina-NGC3324-Master-Discovery-Catalog)** | **[Inspect Cutouts](Carina-NGC3324-Visual-Vetting-Galleries)** | **[Download CSV](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/tables/carina_ngc3324_master_vetted_catalog.csv)**

---

## Study #1 — Orion Nebula (`M42` / Roman `PID 1083`): A Null Result

**Are the faint red point sources in Roman's first Orion images new brown dwarfs and planetary-mass objects?** Mostly not. They are background stars and galaxies seen through the cloud. The study uses Roman WFI First Images (`PID 1083`, PI: C. Hedges, observed 8 Oct 2026, released 7 Dec 2026, `RomanCAL 1.2.0`) in five filters (`F062, F106, F146, F158, F213`).

> **Correction (December 15, 2026).** The first version of this study announced 107 new substellar candidates. They are withdrawn, together with several other results → **[What was withdrawn and why](Orion-M42-Roman-First-Images-Overview#withdrawn-results)**

[![Faint sources observed in the Orion Nebula Cluster and the background predicted from a control field](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/figures/fig18_background_model.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@5f2b98d/roman/orion_m42/outputs/figures/fig18_background_model.svg)

### Quick Highlights
- **Background explains the sample:** a control field off the cloud predicts 38 ± 6 sources of this kind where 44 are observed → **[Read the Overview](Orion-M42-Roman-First-Images-Overview)**
- **Little water absorption:** JWST and HST photometry shows the water bands of cool objects in 13 of 64 tested sources. Eleven of the 13 were identified before, and the other two are close to the limit → **[Browse the Catalog](Orion-M42-Dropout-Catalog)** | **[Download CSV](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/orion_m42/outputs/tables/orion_m42_f062_dropouts_revised.csv)**
- **A flaw in the public mosaics:** parts of them combine images that are misaligned by up to 1.7″, so that stars lose 0.5 to 4 mag. Only 28% of the field has verified photometry → **[Data Quality, and how to check other mosaics](Orion-M42-Commissioning-QA-and-Zero-Point-Audit)**
- **Manuscript and reviews:** what two reviews asked for, and how each point was answered → **[Read More](Orion-M42-Manuscript-and-Valency-Review)**

---

## Navigation

| Study | Wiki Page | Contents |
|---|---|---|
| **Tutorials** | **[Astrophysics Tutorial Index](Astrophysics-Tutorial-Index)** | 5-part progression (Amateur → Advanced Undergrad) + constants & Roman WFI filter guide |
| **Tutorials** | **[1. Light, Magnitudes & Photometry](Tutorial-01-Light-Magnitudes-and-Photometry)** | AB magnitudes, distance modulus, Planck blackbody, Wien & Stefan–Boltzmann derivations |
| **Tutorials** | **[2. Detectors, PSFs, S/N & Astrometry](Tutorial-02-Detectors-PSF-SNR-and-Astrometry)** | Airy diffraction, CCD S/N, optimal aperture ($`R_{\rm opt}=0.673\,\mathrm{FWHM}`$), local sky annuli, Gaia PM |
| **Tutorials** | **[3. Interstellar Dust, $`R_V`$ & NICER](Tutorial-03-Interstellar-Dust-Extinction-and-NICER)** | Radiative transfer, Rayleigh/Mie grain growth, Malmquist/dilution traps, NICER derivation |
| **Tutorials** | **[4. Star Formation, YSOs & Feedback](Tutorial-04-Star-Formation-YSOs-and-Feedback)** | Jeans mass, disk $`T\propto r^{-3/4}`$ SEDs, reddening-free $`Q`$, Strömgren/Spitzer H II feedback |
| **Tutorials** | **[5. Brown Dwarfs & Substellar Physics](Tutorial-05-Brown-Dwarfs-and-Substellar-Physics)** | Electron degeneracy & $`0.075\,M_\odot`$ H-burning limit, $`t^{-5/4}`$ cooling, Honaker+2026 colors |
| **Carina (`PID 1059`)** | **[Cosmic Cliffs Overview](Carina-NGC3324-Cosmic-Cliffs-Overview)** | 7-band $`R_V=3.05`$ extinction law, `15″` NICER map, triple-telescope triggered SF |
| **Carina (`PID 1059`)** | **[Commissioning & Background2D Audit](Carina-NGC3324-Commissioning-QA-and-Background2D-Audit)** | `photom_0098` vs `photom_0097` audit & `Background2D` dark-pillar `F184` fix |
| **Carina (`PID 1059`)** | **[29-Source Master Discovery Catalog](Carina-NGC3324-Master-Discovery-Catalog)** | 16 Class I protostars, 4 JWST MHO outflow hosts, 9 VLM/substellar disk YSOs |
| **Carina (`PID 1059`)** | **[Visual Cutout Vetting Galleries](Carina-NGC3324-Visual-Vetting-Galleries)** | `fig06` outflow/core close-ups + 30-source 6-column cutout vetting galleries |
| **Orion (`PID 1083`)** | **[Overview: A Null Result](Orion-M42-Roman-First-Images-Overview)** | Background test, water-band test, what was learned, withdrawn results, proplyds |
| **Orion (`PID 1083`)** | **[Data Quality](Orion-M42-Commissioning-QA-and-Zero-Point-Audit)** | Misaligned mosaics and how to find them, registration, zero points, depth, spikes |
| **Orion (`PID 1083`)** | **[Dropout Catalog](Orion-M42-Dropout-Catalog)** | The 142 selected sources with the result of every test |
| **Orion (`PID 1083`)** | **[Manuscript & Reviews](Orion-M42-Manuscript-and-Valency-Review)** | Outcome of the 12 review items, AI use |
