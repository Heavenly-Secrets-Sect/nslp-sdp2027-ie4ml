# Research draft (5W1H): IE4ML 2027

> Status: DRAFT for review (2026-12-04, updated with priorities and data check). Framework 5W1H: What, Why, Who, When, Where, How. Data availability: see `data.md` in this folder. Based on the task page, `STATUS.md` and `RESEARCH.md`. No code or experiment exists yet in this repo. Prior-work facts come from `RESEARCH.md` and are not re-verified here.

## Ưu tiên vấn đề (P0 = phải xử lý ngay, P1 = quyết định chất lượng, P2 = nếu còn thời gian)
| Mức | Vấn đề | Vì sao | Hành động |
|---|---|---|---|
| P0 | Định dạng nộp không nhất quán trên trang task | Nộp sai định dạng thì điểm bằng 0 | Đăng ký (tự duyệt), nộp thử ở giai đoạn development |
| P0 | Evaluation mở sớm: ERE 26/12 06:00, NER 28/12 05:00 (GMT+7) | Ít thời gian phát triển hơn các task khác | Đóng băng NER trước 26/12 |
| P0 | Rủi ro nhiễm test: dữ liệu GSAP-NER và model `gesis/gsap-ere-*` đều công khai | Nếu test IE4ML lấy từ các bài GSAP thì dùng chúng là rò rỉ | Hỏi BTC bằng văn bản trước khi dùng (xem `data.md`) |
| P0 | Bắt buộc link code công khai trước 04/01 | Thiếu link thì bị loại | Chuẩn bị repo công khai sớm |
| P1 | Chưa có baseline NER | Mọi thứ khác phụ thuộc vào NER | SciDeBERTa-CS so với SciBERT, CV nhóm theo paper |
| P1 | Loại entity khó (ModelArchitecture, Method) | Kéo micro-F1 xuống | Phân tích lỗi theo loại |
| P2 | ERE mức tài liệu, coreference | Có tính mới nhưng tốn 25 GPU-h | Chỉ làm khi NER ổn và còn thời gian |

## WHAT: bài toán
- **Subtask 1 (NER):** nhận diện entity liên quan đến ML trong full-text bài báo ML. 10 loại: DataSource, Dataset, DatasetGeneric, MLModel, MLModelGeneric, Method, ModelArchitecture, ReferenceLink, Task, URL.
- **Subtask 2 (ERE):** trích xuất đồng thời entity và quan hệ. Trang task liệt kê 20 tên quan hệ nhưng ghi "18" (paper GSAP-ERE có 18 loại; hai tên thêm là `processed` và `versionOf`). `coreference` và `isComparedTo` là quan hệ vô hướng.
- **Metric:** micro P/R/F1 khớp chính xác.
  - NER: entity = doc_id + begin + end + label.
  - ERE: quan hệ = hai span + label, chỉ tính giữa các entity mình dự đoán.
- **Dữ liệu:** JSON Lines, mỗi dòng một tài liệu (câu dạng list token, span là chỉ số token trên toàn tài liệu, hai đầu đều inclusive). `train.jsonl` và `validation.jsonl` có nhãn, `truth.jsonl` bị ẩn.
- **Luật:** cho phép LLM (mở hoặc đóng) và tài nguyên ngoài nếu mô tả trong paper; cấm gán nhãn thủ công dữ liệu dev/test; bắt buộc công khai code trước 04/01/2027.

### Câu hỏi nghiên cứu
- **RQ1:** Encoder khoa học chuyên ngành (SciDeBERTa-CS) có hơn SciBERT rõ rệt cho NER trên bài báo ML không, đặc biệt ở các loại khó (ModelArchitecture, Method)?
- **RQ2:** Mở rộng ngữ cảnh (±1 câu hoặc mức tài liệu) và mô hình hóa coreference có cải thiện ERE so với cách làm theo từng câu của GSAP-ERE không?
- **RQ3:** LLM dùng làm bộ kiểm tra hoặc xếp hạng lại quan hệ (sau một NER fine-tune) có bù được điểm yếu của LLM prompting thuần (RE+ chỉ 8.2) không?

## WHY: tại sao đáng làm
- Khoảng cách giữa mô hình fine-tune và LLM rất lớn: HGERE đạt NER 80.6 / RE+ 46.9, trong khi Qwen2.5-72B prompting chỉ 44.4 / 8.2. Còn nhiều chỗ để cải thiện và để phân tích.
- GSAP-ERE làm ở mức câu, trong khi nhiều quan hệ (coreference, isPartOf) vượt qua ranh giới câu: hướng mức tài liệu có tính mới.
- Ứng dụng: xây knowledge graph về mô hình, dataset, phương pháp trong nghiên cứu ML; hỗ trợ tìm kiếm và theo dõi tái lập.

## WHO: ai liên quan
- Ban tổ chức task: Wolf Otto, Hewan Shreshta, Lu Gan, Stefan Dietze (GESIS). Liên hệ qua forum Codabench 18734 hoặc trang của Wolf Otto ở GESIS.
- Tham chiếu:
  - GSAP-NER (EMNLP 2023 Findings): SciDeBERTa-CS tốt nhất (exact 64.6 / partial 73.4); khó nhất là ModelArchitecture (33.9), Method (47.6).
  - GSAP-ERE (AAAI 2026): HGERE (SciBERT, joint) NER 80.6 / RE 54.0 / RE+ 46.9; PL-Marker 72.6 / 41.4 / 36.3.

## WHEN: mốc thời gian
| Mốc | Ngày (GMT+7) |
|---|---|
| ERE: hết giai đoạn development | 26/12/2026 06:00 |
| ERE: giai đoạn evaluation | 26/12/2026 đến 05/01/2027 05:59 |
| NER: hết giai đoạn development | 28/12/2026 07:00 |
| NER: giai đoạn evaluation | 28/12/2026 đến 05/01/2027 04:59 |
| Nộp hệ thống + link code công khai | 04/01/2027 |
| Nộp paper | 11/01/2027 |

Kế hoạch đề xuất:
- Tuần 1: đăng ký (không cần duyệt), tải dữ liệu, nộp thử một file ở giai đoạn development để chốt định dạng.
- Tuần 2: baseline NER (SciDeBERTa-CS so với SciBERT, CV nhóm theo paper).
- Tuần 3: ERE nếu NER ổn. Đóng băng trước 26/12 vì evaluation mở sớm.

## WHERE: dữ liệu, tính toán, nộp bài
- Dữ liệu: tab Files của Codabench 18734 (cần đăng nhập), tải vào `data/` (gitignored).
- Tính toán: Kaggle 2×T4. Một lần chạy HGERE mất khoảng 2.5 giờ trên GPU của tác giả.
- Nộp: Codabench 18734, NER và ERE nộp riêng; paper qua OpenReview.

## HOW: phương pháp
### Hiện trạng
- Chưa bắt đầu: `src/`, `scripts/`, `tests/` còn trống. Chưa có cycle nào.

### Phương pháp ứng viên (ước lượng trên 2×T4, chưa kiểm chứng)
1. **Span-pair HGERE hoặc PL-Marker** với SciDeBERTa-CS và cửa sổ ngữ cảnh ±1 câu: 15-25 GPU-h, an toàn nhất. Dự phòng: PL-Marker với SciBERT.
2. **Generative LoRA** (Qwen2.5-7B hoặc Flan-T5, sinh triple dạng tuyến tính): 20-40 GPU-h, có thể yếu hơn.
3. **Ensemble NER fine-tune + LLM kiểm tra quan hệ:** khoảng 20 GPU-h.
4. **ERE mức tài liệu có coreference:** khoảng 25 GPU-h, có tính mới nhưng rủi ro về thời gian.

### Thiết kế đánh giá đề xuất
- Làm NER trước vì giai đoạn evaluation của NER mở sau ERE nhưng là nền cho ERE.
- 5-fold CV nhóm theo paper trên train + validation, 3 seed.
- Kill criterion: bỏ SciDeBERTa-CS nếu không hơn SciBERT quá 1 SD. Chỉ làm ERE khi baseline NER chạy ổn.

### Đóng góp dự kiến cho paper
- So sánh encoder và ngữ cảnh cho NER/ERE trên full-text bài báo ML; phân tích lỗi theo loại entity khó.
- Nếu kịp: thử nghiệm ngữ cảnh mức tài liệu cho quan hệ vượt câu.

## Rủi ro và câu hỏi mở
- Trang task không nhất quán về định dạng nộp (`predicted_ner`/`predicted_rel` so với `entities`/`relations`; `trainedOn` so với `isTrainedOn`): cần kiểm tra bằng một lần nộp ở giai đoạn development.
- Chưa biết số tài liệu mỗi split.
- Giai đoạn evaluation mở sớm (26/12, 28/12): thời gian phát triển ngắn hơn các task khác.
- Chi phí GPU cao nhất trong 4 task.
- Dữ liệu GSAP-NER và model `gesis/gsap-ere-*` công khai: nguy cơ nhiễm test (xem `data.md`).
