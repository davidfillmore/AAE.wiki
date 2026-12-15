# Orion Nebula (`M42` / `PID 1083`): Manuscript and Reviews

> **Manuscript:** *Faint Optical Dropouts in the Orion Nebula Cluster from Roman Commissioning Observations: A Background-Dominated Sample*  
> **Author:** David Fillmore (`fillmore@ucar.edu`) — ¹NSF National Center for Atmospheric Research · ²NASA Langley Research Center  
> **Version:** draft v0.2.0 (December 15, 2026, 10 pages). Its results, scripts, and tables are public in [`roman/orion_m42`](https://github.com/davidfillmore/AAE/tree/main/roman/orion_m42).  
> **Earlier version:** v0.1.0 (December 14, 2026), *Deep Substellar and Planetary-Mass Candidates in the Orion Nebula Cluster from Nancy Grace Roman Space Telescope Commissioning Observations*. **Its main conclusion is withdrawn.**

---

## 1. What Changed Between the Versions

Version 0.1.0 presented 107 faint red sources as new substellar candidates. The Valency Hub review (12 items) and an internal consistency review (6 items) pointed out that nothing in the selection separates a young substellar object from a reddened background star. Version 0.2.0 answers every item with new analysis, and the analysis reverses the conclusion: most of the sources are background stars and galaxies.

The reviews did not ask about one further problem, which the new tests revealed: parts of the public mosaics combine [misaligned images](Orion-M42-Commissioning-QA-and-Zero-Point-Audit#1-misaligned-images-inside-the-mosaics). Several results of v0.1.0 came from light lost there.

## 2. Outcome of the Valency Review

| Item | Request | Outcome |
|---|---|---|
| **W1** | Separate the apparent magnitude limit from intrinsic luminosity | Done. With calibrated zero points, 141 of 142 sources would be fainter than `M_F213` = 11.2 at the distance of the cluster. Masses hold only for members. |
| **W2** | Distinguish initial and vetted samples; inspect the remaining 46 sources | All 107 were inspected blind, mixed with known stars and artifacts. They are real, compact sources and are no longer presented as candidates. |
| **W3** | Define the spike filter for sources with no core contrast | This occurs for 6 of 6,227 entries, none of them a dropout. |
| **W4** | Measure what the spike filter misses | Ridges narrower than a star can pass (7 to 34%). Stricter versions reject none of the 44 verified dropouts. |
| **W5** | Treat the extinction map as uncertain | 35% of single stars exceed the map by more than 2σ. It is not an upper limit. |
| **W6** | Specify and test the color calibration | Plausible calibrations change the class of 27 to 57 sources. Only 39 of 111 keep their class in all tests. |
| **W7** | Separate reddening from the intrinsic colors of stars | The $`R_V`$ measurement is withdrawn. The slope allows both 3.1 and 5.5. |
| **W8** | Validate the zero points with real passbands | Offsets are 0.26 to 0.42 mag, of which 0.06 to 0.13 mag is our own aperture correction. |
| **W9** | Document and validate the extinction map | Rebuilt and tested on stars with known extinction. The sampling error is 1.3 mag per pixel, not 0.27. |
| **W10** | Test the alignment of the filters with withheld stars | In verified zones 96 to 99% are found, within 22 to 29 mas. This test exposed the misaligned images. |
| **W11** | Estimate the contamination with a control field | 38 ± 6 background sources expected, 44 observed. JWST water-band data give a late-type fraction of 11% (5–23%). |
| **W12** | Validate the statistics of wide pairs | 0.8 to 1.3 chance pairs are expected. The proposed pair #262 + #1183 is withdrawn. |

The internal review asked, among other things, for fits that allow a source to be an ordinary star. 41 of the 44 verified dropouts fit one.

## 3. Use of AI

The manuscript discloses the following:
- **Gemini 4 Neon** (within Google Antigravity, with support from [Google AI Antigravity Science Support](https://antigravity.google/use-cases/science/)) assisted with analysis code, vector figures, literature research, and the bibliography.
- **Claude Fable 5.2** (Anthropic, through Claude Code) carried out the internal review of v0.1.0 and the reanalysis for v0.2.0: it wrote and ran the scripts, produced the figures, and drafted the text. The two readers of the blind inspection and the referee of an internal check were separate instances of the same model.

---

**More:** [Overview](Orion-M42-Roman-First-Images-Overview) · [Data Quality](Orion-M42-Commissioning-QA-and-Zero-Point-Audit) · [Dropout Catalog](Orion-M42-Dropout-Catalog)
