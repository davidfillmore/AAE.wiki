# Carina / NGC 3324 ("Cosmic Cliffs", Roman `PID 1059`): Overview

> **Dataset:** Nancy Grace Roman Space Telescope, Wide Field Instrument, commissioning Program 1059 (PI: J. Schlieder, observed 23 Oct 2026, `RomanCAL 1.2.0`). Four skycells (`9.1′ × 9.1′`, `6.2 × 6.2 pc` at `2.35 kpc`) in all eight filters from `F062` to `F213`, with `92,620` sources, and four control skycells away from the nebula. The tests also use published JWST photometry ([Crompvoets et al. 2024](https://doi.org/10.3847/1538-3881/ad51fc)).  
> **Full report, code, and tables:** [`roman/carina_ngc3324`](https://github.com/davidfillmore/AAE/tree/main/roman/carina_ngc3324) · [RESULTS.md](https://github.com/davidfillmore/AAE/blob/main/roman/carina_ngc3324/RESULTS.md)

> **Correction (December 15, 2026).** The first version of this page reported 239 young stars, 29 discoveries, and a surge of protostars behind the Cosmic Cliffs. Tests with a control field and with JWST do not confirm the surge. Many of the young stars are real: 34 of the 239 are confirmed and 32 remain candidates. Of the 29 discoveries, 3 are confirmed and 3 remain candidates.

[![Roman mosaic of NGC 3324 and the Cosmic Cliffs](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig01_carina_footprint_and_astrometry_qa.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/carina_ngc3324/outputs/figures/fig01_carina_footprint_and_astrometry_qa.svg)

---

## The Scene

The massive star HD 92206 in the cluster NGC 3324 floods its surroundings with ultraviolet light. It has blown a cavity, Gum 31, into the cloud in which it was born. The bright edge of the cloud is known as the Cosmic Cliffs. Does the star's radiation squeeze the cloud and trigger the birth of new stars behind the edge?

Our first analysis seemed to show just that: protostars appeared five to six times more common directly behind the cliffs.

## How Dust Misled Us

Young stars are surrounded by warm dust, which makes them unusually bright in the infrared. Our first analysis looked for this excess at 2.1 µm, the longest wavelength that Roman can see. Cold dust in the cloud also reddens every star behind it, so the search was designed to cancel that effect.

It does not cancel completely. The thicker the cloud, the larger the apparent excess of a perfectly ordinary star. Behind the cliffs the cloud is thick, and dust changed the count in two ways:

1. **It let ordinary stars in.** Background stars slipped over the limit.
2. **It changed the label.** We had called very red sources "protostars". The same kind of young star counted as an older type in front of the cloud and as a protostar behind it.

[![Dust raises the index of ordinary stars, and JWST shows which sources have warm dust](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig08_carina_dust_effect.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@acc8c3e/roman/carina_ngc3324/outputs/figures/fig08_carina_dust_effect.svg)

*(a) The excess index of ordinary stars rises with reddening. (b) A control field without a young cluster, placed behind dust in the computer, produces "protostars". (c) The same "protostars" seen by JWST at 4.4 µm: blue sources have warm dust around them, orange ones are ordinary stars. Markers in (a) and (c) are the published sources behind the edge.*

## What JWST Shows

JWST observed a third of our field at 4.4 µm, where warm dust stands out far more clearly.

- Of 27 "protostars" that JWST measured behind the edge, 11 have warm dust, 10 are ordinary stars, and 6 are unclear.
- **Young stars are as common in front of the edge as behind it:** 5.0 ± 1.6 and 7.1 ± 1.7 per square parsec in the two zones in front, 5.7 ± 1.4 directly behind. Deeper in the cloud there are almost none. The data exclude the reported surge, but not a modest increase.
- JWST alone, which also sees sources that Roman misses, shows the same: 7 per square parsec in front, 8 directly behind, and fewer than one farther in.
- The very reddest sources hug the edge: 13 of 18 lie within 0.23 pc of it, and 6 are proposed driving stars of outflows. Roman can hardly see them.

[![Where the young stars are, and how they compare with the first version and the control field](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig09_carina_revised_candidates.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@acc8c3e/roman/carina_ngc3324/outputs/figures/fig09_carina_revised_candidates.svg)

*(a) Positions of the young stars. (b) Sources per square parsec by distance from the edge: the "protostars" of the first version, and all sources with a strong excess in JWST data. (c) Sources that pass all Roman checks in Carina and in the control field.*

## Is Star Formation Triggered at the Cliffs?

Stars do form at the edge. JWST images show about two dozen outflows from young stars there ([Reiter et al. 2022](https://doi.org/10.1093/mnras/stac2820)). Whether the radiation of HD 92206 triggered them is open. Roman's colors do not answer the question.

## What Remains

- **34 young stars confirmed with JWST and 32 good candidates** where JWST has no data. They surround the cluster NGC 3324. Two of them are the stars of the candidate jets HH c-3 and HH c-4.
- **118 undecided sources.** Many are probably real, but Roman alone cannot tell. Of these, 5 have an excess in JWST data but are so faint that they may be galaxies.
- **55 withdrawn:** probable galaxies, ordinary stars, and image artefacts.

**[Browse the catalog and the fate of the 29 discoveries →](Carina-NGC3324-Candidate-Catalog)**

## Dust in NGC 3324

*These results of the first analysis do not depend on the search for young stars and were not repeated.*

- **Normal dust.** Colors of 36,856 stars in seven filters give $`R_V = 3.05 \pm 0.21`$, as in most of the Milky Way. The dust trend of the new tests agrees with such a law.
- **A map of the cloud.** The extinction rises from about 4 mag in the cavity to 20–28.6 mag in the densest ridges, at a resolution of 15″. The gas in the field weighs about 3,500 solar masses.

[![Extinction law and extinction map of NGC 3324](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig03_carina_8band_extinction_law_and_nicer.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/carina_ngc3324/outputs/figures/fig03_carina_8band_extinction_law_and_nicer.svg)

## Close-Ups of Known Outflows and Cores

Roman shows the shock waves of the jets HH 1002 and HH 1003A (glowing hydrogen in `F062`) and the dense cores of the cloud in eight filters. The titles in the figure still carry the interpretation of the first version.

[![Close-ups of outflows and dense cores](https://raw.githubusercontent.com/davidfillmore/AAE/main/roman/carina_ngc3324/outputs/figures/fig06_carina_outflows_and_cores_8band.svg)](https://cdn.jsdelivr.net/gh/davidfillmore/AAE@16ff781/roman/carina_ngc3324/outputs/figures/fig06_carina_outflows_and_cores_8band.svg)

---

**More:** [Data Quality](Carina-NGC3324-Commissioning-QA-and-Background2D-Audit) · [Candidate Catalog](Carina-NGC3324-Candidate-Catalog) · [The same kind of test in Orion](Orion-M42-Roman-First-Images-Overview)
