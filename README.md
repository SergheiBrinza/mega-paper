# mega-paper

mega-paper defines the input bundle for an AI paper engine that may write only what the author's notes, data table, units and verified references contain. The project consists of a documented author template and one fully synthetic demo paper (heat conduction in the one-dimensional beta-FPUT chain) used as a test fixture. When the engine read the template, untouched notes gave 0 facts and the uncommented examples gave 21 facts.

## In short

- 2 parts: an author template and a synthetic demo bundle, 14 files and 654 lines in total, no executable code.
- The demo bundle has 21 fact lines, a 5-row data table for chain lengths N = 64 to 1024 and 8 BibTeX entries, one of them a deliberately fake reference that must never be cited.
- A citation is kept only if a note names its key or first author's surname and shares at least 2 content words with the sentence.
- A short-communication form is suggested when the material is at most 30 facts, 4 results, 2 tables and 2 figures.

<p align="center"><img src="figures/demo_bundle_kappa.png" width="85%" alt="The synthetic demo bundle: kappa by chain length with error bars, and the single Green-Kubo value at N = 256."></p>
<p align="center"><em>The synthetic demo bundle: kappa by chain length with error bars, and the single Green-Kubo value at N = 256.</em></p>

## What it does

The bundle is the contract between an author and the science module of a separate paper editor. The engine may not go beyond it:

- `notes.md`: one non-empty line is one fact; lines starting with `#` are comments; `Authors:` and `Affiliation:` lines are read by code.
- `results.csv`: the data table. Table values are substituted into the text by code, not written by the model.
- `units.yaml`: units, symbols, names, abbreviations and forbidden phrases.
- `refs.bib`: the bibliography. Entries are verified before they may be cited.

Anything missing appears in the draft as a labelled placeholder (`[AUTHOR INPUT REQUIRED: ...]`) instead of a guessed value.

## Method

Rules documented in the template, each tied to the engine file and function it comes from (as documented; not verified in this project):

- Numbers need provenance: any number in the text that is not in the notes or the CSV is flagged red.
- Units: a unit in the CSV header (for example `kappa [W/(m K)]`) takes priority over `units.yaml`. Columns with the suffix `_err`, `_std`, `_sd`, `_sem` or `_se` are error columns.
- Citations must be earned: a citation without a backing note is removed.
- References are checked against Crossref on DOI, title, first author and year. A DOI that points to another work is red; unresolved entries, often books, are not cited.
- Equations or named laws absent from the notes become `[AUTHOR CONFIRM ...]` blocks.
- Every method parameter must come from the author.
- Placeholder availability data (example.org, unregistered DOIs) is flagged red.
- Before a run, a fit card is offered when a derived quantity depends on at least 3 rows of an increasing parameter column that has an error column.

## Results

The demo bundle is a test fixture, not a study. Its values are synthetic:

| N | kappa | kappa_err | kappa_gk |
|---|---|---|---|
| 64 | 3.12 | 0.05 | |
| 128 | 3.98 | 0.06 | |
| 256 | 5.07 | 0.08 | 5.21 |
| 512 | 6.44 | 0.10 | |
| 1024 | 8.21 | 0.14 | |

Synthetic setup: Langevin baths at T_L = 1.1 and T_R = 0.9, beta = 1, 10 seeds per length, BAOAB integrator with dt = 0.005, reduced units (m = k = k_B = 1).

Engine read-out recorded in the template documentation:

| Check | Outcome |
|---|---|
| Untouched template notes | 0 facts |
| Examples uncommented | 21 facts (19 without author and affiliation lines), 4 results |
| Fit card with 2 example rows | unavailable, needs at least 3 rows |
| refs.bib | both example entries parsed (article with DOI, book without DOI) |

A verification pass found 6 of 6 cited keys present in `refs.bib`, 8 + 2 BibTeX entries readable, and all CSV and YAML files parsing.

## Status and limitations

- Paused. The engine that consumes the bundle is not part of this project, so the bundle does not run on its own.
- `parts/paper-1/README.md` is an older copy of the template documentation that cites engine line numbers; it is due to be removed or updated.
- Only one synthetic fixture exists, from one field of physics.

## Licence

No open licence is granted. The demo bibliography lists metadata of published third-party articles, which remain the work of their authors.

This description: Copyright © 2026 Serghei Brinza. All rights reserved.
