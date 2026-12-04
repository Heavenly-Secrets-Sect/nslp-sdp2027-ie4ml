# Data: IE4ML 2027

> Checked 2026-12-04 via the public Codabench API, GitHub and Hugging Face. "Published" means publicly downloadable now; "N/A" means not released or not visible to us yet. Nothing is downloaded into this repo (`data/` is gitignored).

## Task data (Codabench 18734, Files tab, login required)
| Item | Status | Detail |
|---|---|---|
| `train.jsonl` | Published (login) | labeled; JSON Lines, one document per line; token spans over the whole document, both ends inclusive |
| `validation.jsonl` | Published (login) | labeled |
| Test inputs | Published (login) per task page | unlabeled |
| `truth.jsonl` (test gold) | N/A | hidden |
| Number of documents per split | N/A | not stated; count after download |
| Submission schema | N/A (inconsistent) | page mixes `predicted_ner`/`predicted_rel` with `entities`/`relations`, and `trainedOn` with `isTrainedOn`: verify with a development-phase submission |

## Platform (Codabench 18734, registration auto-approved)
| Phase | Start (UTC) | End (UTC) | GMT+7 |
|---|---|---|---|
| ERE - Development | 2026-11-30 23:00 | 2026-12-25 23:00 | đến 26/12 06:00 |
| NER - Development | 2026-12-01 00:00 | 2026-12-28 00:00 | đến 28/12 07:00 |
| ERE - Evaluation | 2026-12-25 23:00 | 2027-01-04 22:59 | 26/12 06:00 → 05/01 05:59 |
| NER - Evaluation | 2026-12-27 22:00 | 2027-01-04 21:59 | 28/12 05:00 → 05/01 04:59 |

## Related public resources (from the organizers; check contamination before use)
| Item | Status | Source | Note |
|---|---|---|---|
| GSAP-NER dataset (100 ML papers, 10-fold split by publication) | Published | GitHub `ottowg/gsap-ner` (`data/`, incl. predictions); project page data.gesis.org/gsap/gsap-ner; HF mirror `antokun/GSAP-NER` (third party) | Same 100 papers as GSAP-ERE |
| GSAP-ERE annotation guideline + vocabulary | Published | GitHub `ottowg/gsap-ere` (`ERE Annotation Guideline.pdf`, `vocabulary.json`) | Label definitions; useful for the label set |
| GSAP-ERE code (`gsapere`, HGERE fork, MIT) | Published | GitHub `ottowg/gsapere`; `pip install gsapere` | Two-stage pipeline: span pruner + HGERE |
| Pretrained GSAP-ERE models | Published | HF `gesis/gsap-ere-hgere`, `gesis/gsap-ere-pruner`, `gesis/gsap-ere-prune-rules` (2026-06-26) | Strong ready-made baseline |
| GSAP-ERE full dataset download | N/A (not confirmed) | project page is JS-rendered; no direct file found | - |

**Contamination risk (P0):** If the IE4ML test documents come from the GSAP papers, the public GSAP-NER data and the pretrained `gesis/gsap-ere-*` models may already contain test documents or have been trained on them. External resources are allowed if described, but ask the organizers in writing before using GSAP-NER data or the pretrained models for training or initialisation.

## Collection steps
1. Register on Codabench 18734 (auto-approved), download from the Files tab into `data/`.
2. Count documents per split and record the file hashes in `runs.csv`.
3. Make one development-phase submission to fix the output schema.
