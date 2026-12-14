# Astrophysics & Observational Methods Tutorial Series

> **From Backyard Eyepiece to First-Principles Derivations:** A five-part companion guide explaining every physical law, detector technique, extinction model, star-formation diagnostic, and substellar derivation used in the **AAE** Nancy Grace Roman Space Telescope studies of the **Orion Nebula (`M42`, `PID 1083`)** and **Carina / NGC 3324 ("Cosmic Cliffs", `PID 1059`)**.

---

## How to Read This Series

Every tutorial is organized into **three progressive tiers** so readers at any background can enter comfortably and dive as deep as they wish:

| Tier | Target Audience | What You Will Find |
|---|---|---|
| **Level 1 — Conceptual Picture** | Curious amateur astronomers & observers | Plain-language physical intuition, backyard-telescope analogies, and visual diagrams — no calculus required |
| **Level 2 — Quantitative Observational Practice** | Advanced amateurs & introductory undergraduates | Exact working formulas, unit conversions, Roman WFI filter tables, and **worked numerical examples** directly reproducing numbers from our Orion and Carina catalogs |
| **Level 3 — Complete First-Principles Derivations** | Intermediate to advanced undergraduates | Full step-by-step derivations from fundamental physics (radiometry, quantum statistics, Fourier/Gaussian optics, radiative transfer, Lagrange multipliers, fluid dynamics, and electron degeneracy) with numbered equations (`AAE-T1-1` … `AAE-T5-16`) |

---

## Series Roadmap

| Part | Tutorial Page | Key Concepts Covered | Direct Link to AAE Studies |
|---|---|---|---|
| **Part 1** | **[Light, Magnitudes & Photometry](Tutorial-01-Light-Magnitudes-and-Photometry)** | Specific intensity, inverse-square law, Pogson magnitudes, AB flux scale (`31.40 - 2.5 log10 F_nJy`), distance modulus, Planck blackbody derivation, Wien & Stefan–Boltzmann laws, Roman's 8 WFI filters | Orion (`DM = 8.01`) & Carina (`DM = 11.86`) photometric depth (`25.3–26.6 AB`), `MJy/sr → nJy` calibration, why Roman excels at cool objects |
| **Part 2** | **[Detectors, PSFs, Signal-to-Noise & Astrometry](Tutorial-02-Detectors-PSF-SNR-and-Astrometry)** | Airy diffraction (`1.22 λ/D`), 6-vane spider spikes, Gaussian & Moffat PSFs, CCD/CMOS S/N equation, exact derivation of the optimal aperture ($`R_{\rm opt} = 0.673\,\mathrm{FWHM}`$), sky mean vs. median variance, PSF profile fitting, parallax, proper motion, Cramér–Rao centroiding | Orion 6-pair diffraction-spike veto, Carina `Background2D` dark-pillar `F184` discovery (`92.5%` false-positive fix), Gaia DR3 `2016.0 → 2026.8` `8–31 mas` astrometry |
| **Part 3** | **[Interstellar Dust, Extinction Laws ($`R_V`$) & NICER](Tutorial-03-Interstellar-Dust-Extinction-and-NICER)** | Radiative transfer & optical depth ($`A_\lambda = 1.0857\,\tau_\lambda`$), Rayleigh vs. Mie scattering, why dust grain growth raises $`R_V`$, bandpass-shift (Forbes) curvature, Malmquist truncation & regression dilution, complete Lagrange-multiplier derivation of NICER, dust-to-gas mass conversion | Orion grain growth ($`R_V = 5.39`$) vs. Carina standard dust ($`R_V = 3.05 \pm 0.21`$), Carina `15.3″` NICER map (`A_V` up to `28.6 mag`, `~3,511 M_sun` cloud mass) |
| **Part 4** | **[Star Formation, YSOs, Disks & Feedback](Tutorial-04-Star-Formation-YSOs-and-Feedback)** | Virial theorem, Jeans mass & free-fall timescale, angular momentum & circumstellar disk thermal SED ($`T(r) \propto r^{-3/4}`$, $`\nu F_\nu \propto \nu^{4/3}`$), Class 0–III taxonomy, reddening-free $`Q`$-indices, Strömgren spheres, Rydberg recombination lines (`Hα`, `Paα`), Spitzer D-type expansion, photoevaporation vs. triggered collapse | Orion proplyds & Trapezium disk suppression (`33.6% → 9.1%`), Carina `5.0–6.4×` Class I surge & 6-stage triggered age sequence across the Cosmic Cliffs rim |
| **Part 5** | **[Brown Dwarfs, Substellar Physics & Atmospheric Diagnostics](Tutorial-05-Brown-Dwarfs-and-Substellar-Physics)** | Stellar timescales ($`t_{\rm dyn} \ll t_{\rm KH} \ll t_{\rm nuc}`$), Hayashi contraction, Fermi–Dirac electron degeneracy pressure, complete derivation of the Hydrogen-Burning Limit ($`T_{c,\max} \propto M^{4/3}`$, $`M_{\rm HBL} \approx 0.075\,M_\odot`$) & Deuterium-Burning Limit ($`\approx 13\,M_{\rm Jup}`$), brown dwarf cooling law, `1.4 μm` $`\mathrm{H}_2\mathrm{O}`$ & `2.2 μm` $`\mathrm{CH}_4`$ molecular atmospheres, hypothesis testing & contamination priors | Orion 107 brand-new Roman substellar candidates (`54` `Tier1_Gold` PMOs at `~2–12 M_Jup`), first in-flight benchmark of Honaker et al. (2026) Roman color polynomials |

---

## Quick Reference: Fundamental Constants & Roman WFI Parameters

### Physical & Astronomical Constants (SI / IAU 2015 / CODATA 2018)

| Constant | Symbol | Value |
|---|---|---|
| Speed of light | $`c`$ | $`2.99792458 \times 10^8\ \mathrm{m\,s^{-1}}`$ |
| Planck constant | $`h`$ | $`6.62607015 \times 10^{-34}\ \mathrm{J\,s}`$ ($`\hbar = h/2\pi = 1.0545718 \times 10^{-34}\ \mathrm{J\,s}`$) |
| Boltzmann constant | $`k_{\rm B}`$ | $`1.380649 \times 10^{-23}\ \mathrm{J\,K^{-1}}`$ |
| Gravitational constant | $`G`$ | $`6.67430 \times 10^{-11}\ \mathrm{m^3\,kg^{-1}\,s^{-2}}`$ |
| Stefan–Boltzmann constant | $`\sigma`$ | $`5.670374 \times 10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}}`$ |
| Wien displacement constant | $`b`$ | $`2.897772 \times 10^{-3}\ \mathrm{m\,K} = 2897.8\ \mathrm{\mu m\,K}`$ |
| Electron mass / Hydrogen mass | $`m_{\rm e},\,m_{\rm H}`$ | $`9.10938 \times 10^{-31}\ \mathrm{kg}`$, $`1.67356 \times 10^{-27}\ \mathrm{kg}`$ |
| Solar mass / radius / luminosity | $`M_\odot,\,R_\odot,\,L_\odot`$ | $`1.9885 \times 10^{30}\ \mathrm{kg}`$, $`6.957 \times 10^8\ \mathrm{m}`$, $`3.828 \times 10^{26}\ \mathrm{W}`$ |
| Jupiter mass | $`M_{\rm Jup}`$ | $`1.8981 \times 10^{27}\ \mathrm{kg} \approx 9.546 \times 10^{-4}\,M_\odot`$ ($`1\,M_\odot \approx 1047.6\,M_{\rm Jup}`$) |
| Astronomical unit / Parsec | $`\mathrm{AU},\,\mathrm{pc}`$ | $`1.49598 \times 10^{11}\ \mathrm{m}`$, $`3.08568 \times 10^{16}\ \mathrm{m} = 206{,}264.8\ \mathrm{AU}`$ |
| Magnitude–natural-log factor | $`2.5/\ln 10`$ | $`1.085736`$ |

### Nancy Grace Roman Space Telescope Wide Field Instrument (WFI) Imaging Suite

Primary aperture diameter $`D = 2.36\ \mathrm{m}`$; native SCA detector pixel scale $`0.110^{\prime\prime}/\mathrm{px}`$; drizzled L3 coadd pixel scale $`0.0550^{\prime\prime}/\mathrm{px}`$ ($`1\ \mathrm{MJy\,sr^{-1}\,px} = 71.08\ \mathrm{nJy}`$).

| Filter | Pivot $`\lambda`$ ($`\mu\mathrm{m}`$) | Passband Edges ($`\mu\mathrm{m}`$) | Diffraction $`1.22\,\lambda/D`$ | Key Astrophysical Tracers |
|---|---:|---:|---:|---|
| **`F062`** | `0.620` | `0.480 – 0.760` | `0.066″` | Optical continuum, **`Hα` (`0.6565 μm`)** ionization fronts & Herbig–Haro bow shocks |
| **`F087`** | `0.869` | `0.760 – 0.977` | `0.093″` | Red optical / far-red continuum; high-leverage dust $`R_V`$ anchor |
| **`F106`** | `1.060` | `0.927 – 1.192` | `0.113″` | $`Y`$-band; short-wavelength anchor for substellar & YSO colors |
| **`F129`** | `1.293` | `1.131 – 1.454` | `0.138″` | $`J`$-band; penetrates $`A_V \sim 10\text{--}20\ \mathrm{mag}`$ dust walls |
| **`F146`** | `1.464` | `0.927 – 2.000` | `0.156″` | Ultra-wide survey band; straddles the `1.4 μm` $`\mathrm{H}_2\mathrm{O}`$ steam trough |
| **`F158`** | `1.577` | `1.380 – 1.774` | `0.168″` | $`H`$-band; clean photospheric peak of cool brown dwarfs & embedded YSOs |
| **`F184`** | `1.842` | `1.683 – 2.000` | `0.196″` | Narrower $`H/K`$ bridge; captures **`Paα` (`1.8756 μm`)** PDR rims & `1.9 μm` $`\mathrm{H}_2\mathrm{O}`$ |
| **`F213`** | `2.125` | `1.950 – 2.300` | `0.227″` | $`K_s`$-band; warm circumstellar dust excess, **`H₂` (`2.12 μm`)** jets, `2.2 μm` $`\mathrm{CH}_4`$, deepest cloud penetration |

---

## Reproducible Vector Figures

All five multi-panel vector SVG diagrams in this tutorial series are generated from first-principles analytical equations using pure Python 3 standard library code (zero external dependencies) in [`tutorials/plot_tutorial_figures.py`](https://github.com/davidfillmore/AAE/blob/main/tutorials/plot_tutorial_figures.py).

---

## Core References

- **Conceptual & Introductory Astronomy:** Tyson, N. deGrasse, Strauss, M. A., & Gott, J. R. (2016), *Welcome to the Universe: An Astrophysical Tour* (Princeton University Press).
- **Foundational Quantitative Astronomy:** Karttunen, H., Kröger, P., Oja, H., Poutanen, M., & Donner, K. J. (2007), *Fundamental Astronomy*, 5th ed. (Springer).
- **Observational Detectors & Photometry:** Howell, S. B. (2006), *Handbook of CCD Astronomy*, 2nd ed. (Cambridge University Press).
- **Advanced Astrophysics:** Duric, N. (2003), *Advanced Astrophysics* (Cambridge University Press); Rybicki, G. B., & Lightman, A. P. (1979), *Radiative Processes in Astrophysics* (Wiley); Spitzer, L. (1978), *Physical Processes in the Interstellar Medium* (Wiley).
- **Primary Roman & Observational Methods Papers:** Oke & Gunn (1983, *ApJ* 266, 713); Lombardi & Alves (2001, *A&A* 377, 1023); Chabrier & Baraffe (2000, *ARA&A* 38, 337); Gordon et al. (2023, *ApJ* 950, 86); Honaker, Gizis & Rothermich et al. (2026, `arXiv:2612.08216`).

---

**[Start with Part 1: Light, Magnitudes & Photometry →](Tutorial-01-Light-Magnitudes-and-Photometry)** · **[Return to Wiki Home](Home)**
