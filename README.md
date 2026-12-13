# mega-paper

*An input contract for a paper engine that writes only what the author supplied.*

---

**Abstract.** mega-paper defines the bundle that an AI paper engine reads: the author's notes, a data table, units and verified references. The engine may not go beyond it. The project consists of a documented author template and one fully synthetic demo paper on heat conduction in the one-dimensional β-FPUT chain, used as a test fixture. When the engine read the template, untouched notes gave 0 facts and the uncommented examples gave 21.

<p align="center"><img src="figures/bundle_contract.png" width="88%" alt="Bundle contract"></p>

*Source code is kept private and is available on request.*

## 1. The contract

| File | Role |
|---|---|
| `notes.md` | one non-empty line is one fact; `#` lines are comments; `Authors:` and `Affiliation:` lines are read by code |
| `results.csv` | the data table; values are substituted into the text by code, not written by the model |
| `units.yaml` | units, symbols, names, abbreviations and forbidden phrases |
| `refs.bib` | the bibliography; entries are verified before they may be cited |

Anything missing appears in the draft as a labelled placeholder `[AUTHOR INPUT REQUIRED: ...]` instead of a guessed value.

## 2. Rules

Each rule in the template is tied to the engine file and function it comes from.

1. **Numbers need provenance.** Any number not in the notes or the CSV is flagged red.
2. **Units.** A unit in the CSV header (e.g. `kappa [W/(m K)]`) takes priority over `units.yaml`; columns with `_err`, `_std`, `_sd`, `_sem` or `_se` are error columns.
3. **Citations must be earned.** A citation is kept only if a note names its key or first author's surname and shares at least 2 content words with the sentence.
4. **References are checked against Crossref** on DOI, title, first author and year; a DOI that points to another work is red.
5. **Equations or named laws** absent from the notes become `[AUTHOR CONFIRM ...]` blocks.
6. **Every method parameter** must come from the author.
7. **Placeholder availability data** (example.org, unregistered DOIs) is flagged red.
8. **Fit cards** are offered when a derived quantity depends on at least 3 rows of an increasing parameter column with an error column.
9. **Short communication** is suggested for at most 30 facts, 4 results, 2 tables and 2 figures.

## 3. Demo fixture

<p align="center"><img src="figures/demo_kappa.png" width="62%" alt="Demo bundle kappa"></p>

| N | κ | κ err | κ_GK |
|--:|--:|--:|--:|
| 64 | 3.12 | 0.05 | |
| 128 | 3.98 | 0.06 | |
| 256 | 5.07 | 0.08 | 5.21 |
| 512 | 6.44 | 0.10 | |
| 1024 | 8.21 | 0.14 | |

Synthetic setup: Langevin baths at T_L = 1.1 and T_R = 0.9, β = 1, 10 seeds per length, BAOAB integrator with dt = 0.005, reduced units (m = k = k_B = 1). The bundle has 21 fact lines and 8 BibTeX entries, one of them a deliberately fake reference that must never be cited.

## 4. Verification

| Check | Outcome |
|---|---|
| Untouched template notes | 0 facts |
| Examples uncommented | 21 facts (19 without author and affiliation lines), 4 results |
| Fit card with 2 example rows | unavailable, needs at least 3 rows |
| `refs.bib` | both example entries parsed (article with DOI, book without DOI) |
| Cited keys present in `refs.bib` | 6 of 6 |
| CSV and YAML files | all parse |

Template and fixture: 14 files, 654 lines.

---
<small>Copyright © 2026 Serghei Brinza. All rights reserved. The demo bibliography lists metadata of published third-party articles.</small>
