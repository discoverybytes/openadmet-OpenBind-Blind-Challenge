# OpenBind Blind Challenge 1 — Methods Report
## Testing an AI-Generated Docking Program Driven by an AI Workflow

> **Note:** This repository is private until the challenge closes (`2026-12-16 23:59 UTC`). No source code for the docking program is included.

---

## 1. Overview & Experiment Goal

The goal of this submission was straightforward: **test a custom AI-built docking program in a real blind structure-prediction challenge, using AI assistants working within antigravity to execute the entire end-to-end workflow**—from crystal-structure curation and template matching to docking execution, scoring, geometry validation, and packaging. 
No human assessment of the submitted poses.

The final submission contains **400 / 400** poses generated exclusively by the custom AI-generated docking program, scored in place with **GNINA** (used strictly for scoring—no GNINA docking).

### Submission Artifact

| Item | Details |
|---|---|
| **Submission file** | `submissions/submission_ai_docking.zip` (`400` PDB files, `12.2 MB`) |
| **SHA-256** | `efb202bc9bb57149b1efac00436a65314b6bb9e6f5ab568040709adf003536f7` |
| **Leaderboard score** | **64.0% (`128 / 200`)** — `BiSyRMSD 1.927 Å` (`129 / 200`), `LDDT-PLI 0.8173` (`145 / 200`), `LDDT-LP 0.9726`, `199 / 200` PoseBusters |
| **OpenBind format validator** | **Pass** (`0` errors across all `400` files) |
| **PoseBusters (dock mode)** | **399 / 400 pass** ([`docs/posebusters_results.csv`](docs/posebusters_results.csv); `1` tight protein contact on `blind_challenge_163`) |
| **3D chirality check** | **81 / 81** chiral ligands match the exact input stereochemistry |
| **Full template table** | [`docs/template_summary.csv`](docs/template_summary.csv) |
| **Per-ligand selection table** | [`docs/ligand_selection_table.csv`](docs/ligand_selection_table.csv) |

---

## 2. Crystal Structures (Templates) Used and Why

### Curating the Zika Reference Set
The AI workflow queried the PDB for experimental Zika virus NS2B–NS3 protease crystal structures containing non-covalent ligands bound in the active site. After removing buffers, solvents, and surface binders, we kept **136 active-site Zika crystal structures** (41 small fragments and 95 larger drug-like inhibitors; median resolution **1.73 Å**, range **1.25–2.76 Å**).

### Grouping the 400 Blinded Ligands
Each blinded ligand was compared against all 136 co-crystallized Zika ligands by shared chemical substructure and similarity, dividing the 400 ligands into three groups:

1. **Matched to a native crystal template — 323 ligands (57 distinct Zika PDB structures):**
   Each ligand was docked directly into the Zika crystal structure whose bound ligand best matched its chemical core, using that crystal ligand as a 3D positional guide.
2. **Small fragments without a close template — 50 ligands (receptor `7H1S`):**
   Small ligands (`< 18` heavy atoms) without a close substructure match were docked unrestrained into **`7H1S`** (`1.38 Å`), chosen as the representative pocket geometry across the 41 Zika fragment crystal structures.
3. **Larger ligands without a close template — 27 ligands (receptor `7I9K`):**
   Larger ligands (`≥ 18` heavy atoms) without a close substructure match were docked unrestrained into **`7I9K`** (`1.75 Å`), chosen for its open active-site pocket able to accommodate bulkier molecules.

### Main Templates Selected

Fifty-seven distinct Zika crystal structures were used overall (`7H1S` and `7I9K` also serve as native templates for 1 and 3 matched ligands, respectively). The most frequently used structures are summarized below; all 57 are listed in [`docs/template_summary.csv`](docs/template_summary.csv).

| Group | PDB ID | Co-Crystal Ligand | Resolution | Ligands | Median Core Deviation | Why Used |
|---|---|---|---:|---:|---:|---|
| Matched template | **`9RM6`** | `A1JHN` | 1.50 Å | 74 | 0.37 Å | High-resolution crystal matching the largest chemical series |
| Matched template | **`7I9J`** | `A1B89` | 1.74 Å | 69 | 0.44 Å | Native template for the main extended active-site inhibitor series |
| Matched template | **`9RM7`** | `A1JHL` | 1.45 Å | 20 | 0.26 Å | High-resolution analogue of the `9RM6` series |
| Matched template | **`7IA2`** | `A1B8J` | 2.03 Å | 14 | 0.51 Å | Native scaffold match |
| Matched template | **`7I9S`** | `A1B9C` | 1.72 Å | 11 | 0.45 Å | Native scaffold match |
| Matched template | **`7I9W`** | `A1B9F` | 2.19 Å | 10 | 0.31 Å | Native scaffold match |
| Matched template | **`7IA8`** | `A1B8V` | 2.13 Å | 8 | 0.36 Å | Native scaffold match |
| Matched template | **`7IA1`**, **`7IAJ`** *(6 each)* | `A1B8K`, `A1B82` | 2.20–2.53 Å | 12 | 0.33–1.16 Å | Native scaffold matches |
| Matched template | **`7H1N`**, **`7I9L`**, **`7IA3`**, **`7IA4`** *(5 each)* | — | 1.41–2.12 Å | 20 | 0.33–0.56 Å | Native scaffold matches |
| Matched template | **44 additional Zika crystals** *(1–4 ligands each)* | — | 1.36–2.67 Å | 85 | 0.12–1.25 Å | Specific 1-to-1 and small-series crystal matches |
| Unmatched fragments | **`7H1S`** | `A1AJQ` | 1.38 Å | 50 | — | High-resolution representative pocket for small fragments |
| Unmatched larger ligands | **`7I9K`** | `A1B88` | 1.75 Å | 27 | — | Open active-site pocket for bulkier unmatched ligands |

---

## 3. Docking, Scoring, and Pose Selection

### Docking with the Custom AI-Generated Program
- **Protein & pocket setup:** Each matched crystal receptor was prepared with an optimized binding-site hydrogen-bond network and a soft pocket/template scoring field.
- **Matched-template ligands (323 ligands):** Docked with a soft core tether keeping the shared chemical scaffold close to the crystal ligand (`0.39 Å` median core deviation across the 323 ligands; `97.8%` within `1.5 Å` of the crystal core).
- **Unmatched ligands (77 ligands):** Docked unrestrained using only the pocket field (`50` small fragments in `7H1S` and `27` larger ligands in `7I9K`).

### Scoring and Selection Logic
All candidate poses (up to 5 per ligand) were kept at their exact docked coordinates and scored in place using **GNINA** (CNN pose score, CNN affinity, and Vina energy). Poses with inverted 3D chirality or severe steric clashes were filtered out before selecting the final pose:

1. **Matched-template ligands (323 ligands):** Selected the top-scoring pose balancing GNINA pose quality and crystal-core alignment (`314` raw poses selected directly, plus `9` after a light local relaxation to clear tight protein contacts).
2. **Small unmatched fragments (50 ligands in `7H1S`):** Ranked by GNINA scores combined with similarity to the typical active-site contact pattern observed across the 41 Zika fragment crystal structures.
3. **Larger unmatched ligands (27 ligands in `7I9K`):** Ranked by GNINA scores.

---

## 4. Validation & Results

### Pre-Submission Quality Checks
- **Official OpenBind format validator:** `0` errors across all 400 PDB files.
- **PoseBusters (`dock` mode):** `399 / 400` pass ([`docs/posebusters_results.csv`](docs/posebusters_results.csv); `1` tight protein contact on `blind_challenge_163`).
- **3D stereochemistry audit:** `81 / 81` chiral ligands match their exact input stereochemistry.

### Leaderboard Result in Context (200 Publicly Scored Complexes)

| Entry | Success Rate | BiSyRMSD Mean (Passes) | LDDT-PLI Mean (Passes) | LDDT-LP Mean | PoseBusters |
|---|---:|---:|---:|---:|---:|
| **`submission_ai_docking.zip` (This work)** | **64.0% (128/200)** | **1.927 Å (129)** | **0.8173 (145)** | **0.9726** | **199/200** |
| `baseline-OpenBind-0` | 59.5% (119/200) | 3.247 Å (119) | 0.7461 (134) | 0.9069 | 187/200 |
| `baseline-AlphaFold3` | 47.5% (95/200) | 4.043 Å (95) | 0.6875 (120) | 0.8870 | 183/200 |
| `baseline-gnina` | 44.5% (89/200) | 2.781 Å (90) | 0.7028 (101) | 0.9590 | 199/200 |
| `baseline-boltz2` | 29.5% (59/200) | 6.100 Å (60) | 0.5162 (67) | 0.8493 | 177/200 |
| `baseline-smina` | 27.0% (54/200) | 3.753 Å (55) | 0.5975 (63) | 0.9640 | 200/200 |

### Reflections & Lessons Learned

- **Template quality matters:** Earlier exploratory iterations in this project reached up to **71.0% (`142/200`)** when docking primarily into a small curated set of five high-resolution templates (`9RM6`, `7I9J`, `7IA5`, `7IA7`, `7HP7`) with targeted error triage. Automatically splitting ligands across all 57 crystal structures achieved higher receptor accuracy (`LDDT-LP = 0.9777` across PoseBusters-passing complexes; `0.9726` overall with `1` PoseBusters failure), but lower ligand pose accuracy on lower-resolution or partial-occupancy crystals—a clear lesson for future automated docking workflows.
- **Where AI agents excelled (execution, auditing, and scale):** Having AI agents run the workflow end to end made it practical for a single researcher to curate 136 PDB structures, match and dock 400 ligands, run automated rescoring and 3D chirality checks, and pass both PoseBusters and format validation without manually inspecting a single pose. The agents were especially useful for catching subtle data-hygiene bugs (such as partial-occupancy crystal conformers, atom-order changes after rescoring, and formatting edge cases) and keeping every run logged and reproducible.
- **Where AI agents fell short (assumptions, complexity, and overconfidence):** Left unchecked, AI agents tended to over-complicate workflows (such as expanding from 5 clean templates to 57), make silent tool or parameter shortcuts unless explicitly constrained, and over-trust proxy metrics—sometimes predicting larger blind-test gains than materialized or treating small score differences as meaningful.
- **Practical takeaway — AI as an executor, human as the experimentalist:** In this setting, AI agents were most effective as fast, tireless workflow builders and auditors under tight human direction. Human scientific judgment remained critical for framing clean control experiments, challenging over-optimistic interpretations, enforcing statistical rigor, and keeping the modeling strategy simple.
