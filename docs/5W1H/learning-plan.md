# Learning plan: IE4ML 2027

> Status: DRAFT (2026-12-04). Kế hoạch tìm hiểu kiến thức **trước khi bắt đầu thí nghiệm**. Thời gian còn lại đến hạn nộp hệ thống (04/01/2027) khoảng 4 tuần, nên plan gói trong **5 ngày** (khoảng 3-4 giờ mỗi ngày); phần "đọc thêm" chỉ làm khi còn thời gian. Đọc kèm `task-rules-architecture.md`, `data.md`, `codabench.md` trong cùng thư mục.

## Cách dùng
- Mỗi chủ đề có: **kiến thức cần nắm**, **tài liệu**, **tự kiểm tra** (trả lời được thì qua), **đầu ra** (ghi chú hoặc notebook nhỏ).
- Tick `[x]` khi xong. Ghi câu hỏi chưa giải được vào mục "Câu hỏi mở" cuối file.
- Không chạy train trên máy cá nhân; thí nghiệm thật làm theo `PROTOCOL.md` và Kaggle runbook của repo.

## Ngày 0: kiến thức nền chung (bỏ qua nếu đã vững)
- [ ] **Transformer encoder và fine-tune** (BERT, DeBERTa): tokenization, `[CLS]`, fine-tune cho phân loại và gán nhãn token.
  - Tài liệu: Hugging Face LLM/NLP Course, chương 1-3 và 7 (https://huggingface.co/learn/llm-course); Devlin et al. 2019 (BERT, arXiv 1810.04805).
  - Tự kiểm tra: khác nhau giữa bi-encoder và cross-encoder; vì sao cần `offset_mapping` khi gán nhãn token.
- [ ] **Đánh giá thực nghiệm đúng cách:** precision/recall/F1, macro vs micro, grouped cross-validation (nhóm theo tài liệu hoặc claim để tránh rò rỉ), nhiều seed, khoảng tin cậy.
  - Tài liệu: `PROTOCOL.md` của repo; scikit-learn `GroupKFold` docs.
  - Tự kiểm tra: vì sao không chia fold theo dòng; vì sao không dùng leaderboard làm dev set.
- [ ] **LoRA / QLoRA và chạy model lớn trên GPU nhỏ** (2× T4, 16 GB mỗi cái): 4-bit, fp16 vs bf16 (T4 không hỗ trợ bf16), gradient accumulation.
  - Tài liệu: Hu et al. 2021 (LoRA, arXiv 2106.09685); Dettmers et al. 2023 (QLoRA, arXiv 2305.14314); PEFT docs.
  - Tự kiểm tra: ước lượng VRAM cho model 7B ở fp16 và 4-bit.

## Ngày 1: NER và cách mã hóa nhãn
- [ ] **NER như gán nhãn token:** BIO/BIOES, subword và nhãn, `offset_mapping`, exact-match span F1 (seqeval).
  - Tài liệu: HF course chương 7 (token classification); Lample et al. 2016 (arXiv 1603.01360).
- [ ] **Nested NER:** layered BIO, per-type BIO, span-based (liệt kê span + phân loại).
  - Tài liệu: Fu et al. 2021 (SpanNER, arXiv 2106.00641); Ju et al. 2018, layered nested NER (aclanthology.org/N18-1131).
  - Tự kiểm tra: vì sao BIO một tầng không biểu diễn được entity lồng nhau.

## Ngày 2: Encoder khoa học và dữ liệu GSAP
- [ ] **SciBERT, SciDeBERTa-CS, DeBERTa-v3:** từ vựng khoa học, độ dài 512, sliding window cho full-text.
  - Tài liệu: Beltagy et al. 2019 (SciBERT, arXiv 1903.10676); He et al. 2021 (DeBERTa-v3, arXiv 2111.09543).
- [ ] **Đọc kỹ GSAP-NER** (arXiv 2311.09860): định nghĩa 10 loại, độ đồng thuận annotator, kết quả theo loại.
  - Tự kiểm tra: phân biệt MLModel / ModelArchitecture / MLModelGeneric bằng ví dụ tự đặt.

## Ngày 3: Relation extraction
- [ ] **Pipeline vs joint ERE:** PURE, PL-Marker (typed markers, packed levitated markers).
  - Tài liệu: Zhong & Chen 2021 (PURE, arXiv 2010.12812); Ye et al. 2022 (PL-Marker, arXiv 2109.06067).
- [ ] **HGERE:** span pruner + hypergraph neural network, joint inference.
  - Tài liệu: Yan et al. 2023 (HGERE, "Joint Entity and Relation Extraction with Span Pruning and Hypergraph Neural Networks", arXiv 2310.17238); repo `ottowg/gsapere`.
  - Tự kiểm tra: vì sao cần span pruner (số span ứng viên tăng theo bình phương độ dài câu).
- [ ] **Metric RE vs RE+** và quan hệ vô hướng (coreference, isComparedTo).

## Ngày 4: GSAP-ERE và pipeline của ban tổ chức
- [ ] **Đọc kỹ GSAP-ERE** (arXiv 2511.09411): 18 quan hệ, nhóm khó (Model Design, Task Binding), vì sao LLM prompting chỉ đạt RE+ 8.2.
- [ ] **Đọc code `gsapere`:** định dạng JSONL (`predicted_ner`, `predicted_rel`, index inclusive), config train, VRAM khoảng 24 GB → cách chạy trên T4.
  - Tự kiểm tra: đổi một tài liệu mẫu sang định dạng nộp bằng tay.

## Ngày 5: Tổng hợp
- [ ] Liệt kê câu hỏi gửi BTC: định dạng nộp, nhiễm test với GSAP công khai, có được khởi tạo từ `gesis/gsap-ere-*` không.
- [ ] Vẽ kế hoạch: NER baseline (SciDeBERTa-CS vs SciBERT) → ERE (fine-tune `gsapere`) → hướng mức tài liệu nếu còn thời gian.
- [ ] Viết giả thuyết C1 với tiêu chí dừng; nhớ hạn đóng băng trước 26/12.

## Đọc thêm (nếu còn thời gian)
- SciERC (Luan et al. 2018, arXiv 1808.09602); SciER (2024); document-level RE (DocRED, arXiv 1906.06127); LLM-based IE survey.

## Câu hỏi mở (điền trong lúc học)
- 

## Đầu ra mong đợi sau 5 ngày
- Ghi chú ngắn cho từng chủ đề (có thể đặt trong thư mục này, ví dụ `notes-<chu-de>.md`).
- Trả lời được các câu "tự kiểm tra".
- Một danh sách giả thuyết cho cycle C1 (một giả thuyết, một tiêu chí dừng) để đưa vào `cycles.md` khi bắt đầu thí nghiệm.
