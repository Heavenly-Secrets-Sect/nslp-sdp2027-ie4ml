# RESEARCH: nslp-sdp2027-ie4ml
Last updated: 2026-12-02. Not imported by CLAUDE.md (long): read it when planning a cycle. Items marked [U] are unverified.

## Verified spec facts (Codabench 18734, read 2026-12-02)
- Two separate Codabench tasks (NER and ERE); no approval; NER development until 28 Dec 07:00, evaluation 28 Dec to 5 Jan 04:59; ERE development until 26 Dec 06:00, evaluation 26 Dec to 5 Jan 05:59 (GMT+7); system deadline 4 Jan. Open and closed models (including LLMs) and external resources allowed if described in the paper; manual annotation of dev/test not allowed; releasing the code is MANDATORY (public link by 4 Jan). Exact-match micro P/R/F1; ERE scores relations only between your predicted entities.
- The page is inconsistent on the submission format (predicted_ner/predicted_rel vs entities/relations; trainedOn vs isTrainedOn; 20 relation names vs "18"): verify with a dev-phase submission. GSAP-ERE has 18 relation types in the paper; the extra names are processed and versionOf.
## Prior work (researcher report; [U] = unverified)
- GSAP-NER (EMNLP 2023 Findings, arxiv 2311.09860): 100 papers, 54,598 mentions, 10-fold CV grouped by publication; per-type-group BIO tagging for nesting; SciDeBERTa-CS best (exact 64.6 / partial 73.4); hardest types ModelArchitecture (33.9), Method (47.6), DataSource, Task; data and code at data.gesis.org/gsap/gsap-ner.
- GSAP-ERE (AAAI 2026, arxiv 2511.09411): 62,619 mentions and 35,302 relations over the same 100 papers, sentence-level, 80/10/10 by publication. HGERE (SciBERT, joint) NER 80.6 / RE 54.0 / RE+ 46.9; PL-Marker 72.6 / 41.4 / 36.3; prompted Qwen2.5-72B 44.4 / 10.1 / 8.2. One HGERE run ~2.5 h on the authors' GPUs. Code and data announced at data.gesis.org/gsap/gsap-ere (not confirmed live; gsapere-pipeline not found).
## Candidate methods (estimates on 2xT4 [U])
1. Span-pair HGERE or PL-Marker with SciDeBERTa-CS and a +-1 sentence context window: 15-25 GPU-h (safest). Backup: PL-Marker with SciBERT.
2. Generative LoRA (Qwen2.5-7B or Flan-T5, linearised triples): 20-40 GPU-h, likely weaker.
3. Fine-tuned NER ensemble + LLM relation verifier or re-ranker: ~20 GPU-h.
4. Document-level coreference-aware ERE (GSAP-ERE is sentence-level; coreference and isPartOf relations): ~25 GPU-h, novel.
## First cycle and kill criterion
NER first (window opens first): 5-fold CV grouped by paper on train+validation, SciDeBERTa-CS vs SciBERT, 3 seeds; kill SciDeBERTa-CS if it does not beat SciBERT by more than 1 SD. Attempt ERE only if the NER baseline works. Freeze before 26 Dec.
## Shared code with READNER
Span/token data model, sliding-window encoder, nested-BIO/span decoders, CV harness, seed ensembling. Keep the methods of the two papers different: relation heads, sentence-pair context and document-level coreference here; markdown features, gazetteers and code-point offsets in READNER.
