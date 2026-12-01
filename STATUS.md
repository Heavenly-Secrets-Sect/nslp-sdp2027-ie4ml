# STATUS: nslp-sdp2027-ie4ml
Last updated: 2026-12-02. Update this file at the end of every working session. Research details: RESEARCH.md.

## Task
- NSLP-SDP 2027 IE4ML (NER first): https://nfdi4ds.github.io/nslp-sdp-2027/docs/ie4ml_shared_task.html
- Platform: Codabench 18734; two separate tasks (NER, ERE: submit to each separately). Registration needs no approval.
- Data: Codabench Files tab (login needed): JSON Lines, one document per line (doc_id, sentences as token lists, doc_token_spans, empty ner/relations); train.jsonl and validation.jsonl labeled; truth.jsonl hidden. Spans are token indices over the whole document, both inclusive. 10 entity types (DataSource, Dataset, DatasetGeneric, MLModel, MLModelGeneric, Method, ModelArchitecture, ReferenceLink, Task, URL). 20 relation names are listed although the page says 18 (coreference and isComparedTo are undirected).
- Metric: Exact-match micro precision/recall/F1; NER entity = doc_id + begin + end + label; ERE relation = both spans + label; ERE also reports NER scores and scores relations only between your predicted entities.
- Rules: LLMs (open or closed) and external resources allowed but must be described in the paper; manual annotation of dev/test documents is not allowed; releasing the code is MANDATORY: share a public code link by 4 Jan 2027 or the system is excluded.
- Dates: NER: development until 28 Dec 07:00 (GMT+7), evaluation 28 Dec to 5 Jan 04:59. ERE: development until 26 Dec 06:00, evaluation 26 Dec to 5 Jan 05:59. System deadline 4 Jan 2027; paper 11 Jan; notification 8 Feb; camera-ready 16 Feb. Double-blind (the code link goes to organizers only, not into the paper).

## Current state
- Phase: Khởi động (not started; data now released)
- Not started. The page is inconsistent about the submission format (a `predicted_ner`/`predicted_rel` layout versus `entities`/`relations` keys; relation labels `trainedOn` versus `isTrainedOn`): verify with a dev-phase submission.
- Numbers: GSAP-ERE paper: HGERE NER 80.6, RE+ 46.9; prompting LLM NER 44.4.

## Next step
- Register and download; NER first with an encoder (token classification, document-grouped CV), ERE only if the NER baseline works. Evaluation windows open 26/28 Dec, so freeze early.

## Open questions and unverified items
- Exact submission schema (page inconsistent); number of documents per split; public code link must exist by 4 Jan.
