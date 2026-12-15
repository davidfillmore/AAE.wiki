# Astronomy and Astrophysics Explorer (`AAE`) Wiki

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25174034.svg)](https://doi.org/10.5281/zenodo.25174034)

Welcome to the illustrated atlas and technical notes for **Astronomy and Astrophysics Explorer ([davidfillmore/AAE](https://github.com/davidfillmore/AAE))** — an open-science repository of reproducible astrophysics analyses, catalogs, and cutout atlases built from public space-telescope data.

> **New to observational astrophysics or want the complete math behind our methods?** Start with our five-part **[Astrophysics & Observational Methods Tutorial Series](Astrophysics-Tutorial-Index)** — progressing from intuitive amateur concepts through worked Roman Space Telescope examples to complete undergraduate derivations with original vector diagrams.

---

## Study #2 — Carina / NGC 3324 ("Cosmic Cliffs", Roman `PID 1059`)

**Does the radiation of a massive star trigger the birth of new stars at the Cosmic Cliffs?** Our first analysis seemed to show a surge of protostars there. JWST data do not confirm it, but they do confirm many of the young stars themselves. The study uses Roman WFI First Images (`PID 1059`, PI: J. Schlieder, observed 23 Oct 2026, released 7 Dec 2026, `RomanCAL 1.2.0`) in all eight filters.

> **Correction (December 15, 2026).** The first version of this study reported 239 young stars, 29 discoveries, and triggered star formation. Of the 239, 34 are confirmed with JWST and 32 remain candidates. Of the 29, 3 are confirmed and 3 remain candidates → **[What happened](Carina-NGC3324-Cosmic-Cliffs-Overview#how-dust-misled-us)**

[![Where the young stars are, and how they compare with the first version and the control field](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig09_carina_revised_candidates.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@acc8c3e/roman/carina_ngc3324/outputs/figures/fig09_carina_revised_candidates.svg)

### Quick Highlights
- **No surge behind the cliffs:** young stars are as common in front of the edge (5.0 ± 1.6 and 7.1 ± 1.7 per square parsec) as directly behind it (5.7 ± 1.4), and rare deeper in the cloud → **[Read the Overview](Carina-NGC3324-Cosmic-Cliffs-Overview)**
- **Confirmed young stars:** 34 sources have a clear infrared excess at 4.4 µm. Two of them are the stars of candidate jets → **[Browse the Catalog](Carina-NGC3324-Candidate-Catalog)** | **[Download CSV](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/tables/carina_ngc3324_candidates_revised.csv)**
- **Two pitfalls for other studies:** "reddening-free" colors that are not free of reddening, and a bias of the official catalog next to bright nebulosity → **[Data Quality](Carina-NGC3324-Commissioning-QA-and-Background2D-Audit)**
- **Dust law and map of the cloud:** colors in seven filters give $`R_V = 3.05 \pm 0.21`$, as in most of the Milky Way, and a map with 15″ resolution that peaks at `A_V = 28.6 mag` → **[Dust in NGC 3324](Carina-NGC3324-Cosmic-Cliffs-Overview#dust-in-ngc-3324)**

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
| **Carina (`PID 1059`)** | **[Cosmic Cliffs Overview](Carina-NGC3324-Cosmic-Cliffs-Overview)** | Why the surge of protostars is not confirmed, what JWST shows, dust law, known outflows |
| **Carina (`PID 1059`)** | **[Data Quality](Carina-NGC3324-Commissioning-QA-and-Background2D-Audit)** | Alignment, zero points, bias next to nebulosity, "reddening-free" colors |
| **Carina (`PID 1059`)** | **[Candidate Catalog](Carina-NGC3324-Candidate-Catalog)** | 34 confirmed sources, 32 candidates, and what became of the 29 discoveries |
| **Orion (`PID 1083`)** | **[Overview: A Null Result](Orion-M42-Roman-First-Images-Overview)** | Background test, water-band test, what was learned, withdrawn results, proplyds |
| **Orion (`PID 1083`)** | **[Data Quality](Orion-M42-Commissioning-QA-and-Zero-Point-Audit)** | Misaligned mosaics and how to find them, registration, zero points, depth, spikes |
| **Orion (`PID 1083`)** | **[Dropout Catalog](Orion-M42-Dropout-Catalog)** | The 142 selected sources with the result of every test |
| **Orion (`PID 1083`)** | **[Manuscript & Reviews](Orion-M42-Manuscript-and-Valency-Review)** | Outcome of the 12 review items, AI use |
