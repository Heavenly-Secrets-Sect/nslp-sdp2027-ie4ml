# IE4ML 2027: vấn đề, luật chơi, yêu cầu và kiến trúc model

> Status: DRAFT (2026-12-04). Nguồn: trang task, paper GSAP-NER (arXiv 2311.09860), paper GSAP-ERE (arXiv 2511.09411), README repo `ottowg/gsapere`. Trang Codabench không đọc được bằng công cụ tự động hôm nay; các luật lấy từ Codabench được ghi trong `STATUS.md` (đọc ngày 2026-12-02). Mục nào chưa kiểm chứng được ghi rõ.

## 1. Vấn đề cần giải

### Bài toán
Từ full-text bài báo ML, trích xuất:
- **Subtask 1 (NER):** các entity liên quan đến ML, kèm vị trí và loại.
- **Subtask 2 (ERE):** entity và quan hệ có hướng giữa chúng, làm đồng thời.

Mục tiêu dài hạn: dựng knowledge graph về model, dataset, phương pháp trong nghiên cứu ML.

### 10 loại entity (định nghĩa theo GSAP-NER)
| Loại | Ý nghĩa | Ví dụ |
|---|---|---|
| MLModel | Model cụ thể, chạy được | "ResNet-50" |
| ModelArchitecture | Kiến trúc ở mức khái niệm | "ResNets" |
| MLModelGeneric | Nhắc tới model không có tên | "our model" |
| Method | Kỹ thuật không phải model | "word embedding" |
| Task | Bài toán ML | "question answering" |
| Dataset | Dataset có tên | "SQuAD" |
| DatasetGeneric | Nhắc tới dataset không có tên | "the dataset" |
| DataSource | Nguồn dữ liệu không ổn định | "Twitter", "Google" |
| ReferenceLink | Trích dẫn gắn với tài liệu tham khảo | "[12]" |
| URL | Đường link | |

- Entity có thể **lồng nhau (nested) và chồng lấn**: ví dụ một span ModelArchitecture chứa tên model bên trong.

### Quan hệ (GSAP-ERE: 18 loại, 7 nhóm)
| Nhóm | Quan hệ |
|---|---|
| Model Design | usedFor, architecture, isBasedOn |
| Task Binding | appliedTo, benchmarkFor |
| Data Usage | trainedOn, evaluatedOn |
| Data Provenance | sourcedFrom, transformedFrom, generatedBy |
| Data Properties | size, hasInstanceType |
| Peer | coreference, isPartOf, isHyponymOf, isComparedTo |
| Referencing | citation, url |

- Trang task liệt kê 20 tên (thêm `processed`, `versionOf`) nhưng ghi "18". `coreference` và `isComparedTo` là quan hệ vô hướng.
- Annotation của GSAP-ERE ở **mức câu**: quan hệ chỉ nối hai entity trong cùng một câu. Paper ghi trích xuất mức tài liệu là việc của tương lai.

### Dữ liệu gốc
- **GSAP-NER:** 100 bài full-text arXiv về ML.
  - Chọn bài: 50 bài được link từ các model phổ biến trên Hugging Face, 50 bài ngẫu nhiên thuộc cs.LG (2018-2022).
  - Gán nhãn: 3 annotator trên INCEpTION. Tổng 54,598 span (23,359 span khác nhau).
  - Độ đồng thuận giữa annotator (exact F1): toàn bộ 61.4; MLModel 72.1, ModelArchitecture chỉ 23.7, Method 47.0. Ngay cả con người cũng bất đồng nhiều ở các loại khó.
- **GSAP-ERE:** cùng 100 bài, bổ sung quan hệ. Tổng 62,619 entity và 35,302 quan hệ.
  - Split theo bài: 80 train / 10 val / 10 test.
  - Đồng thuận quan hệ (RE+): 53.7. Thấp nhất là Model Design (38.4) và Task Binding (40.6).

## 2. Luật chơi
Theo `STATUS.md`, đọc từ Codabench ngày 2026-12-02:
- **Được phép:** LLM mở hoặc đóng và tài nguyên ngoài, với điều kiện mô tả trong paper.
- **Cấm:** gán nhãn thủ công các tài liệu dev hoặc test.
- **Bắt buộc:** công khai code (link public) trước 04/01/2027, nếu không thì bị loại.
- **Nộp riêng:** NER và ERE là hai task riêng trên Codabench 18734. Đăng ký tự duyệt.
- **Phase** (UTC, xem thêm `codabench.md`):
  - ERE: dev đến 25/12 23:00, evaluation 25/12 23:00 → 04/01 22:59.
  - NER: dev đến 28/12 00:00, evaluation 27/12 22:00 → 04/01 21:59.

## 3. Yêu cầu đầu vào, đầu ra và chấm điểm
- **Input:** JSON Lines, mỗi dòng là một tài liệu gồm `doc_id`, `sentences` (list các list token) và `doc_token_spans`.
- **Output:** entity dạng `[start, end, label]` và quan hệ dạng `[subj_start, subj_end, obj_start, obj_end, label]`.
  - Chỉ số token tính trên **toàn tài liệu**, `end` **inclusive**.
  - README của `gsapere` dùng khóa `predicted_ner` / `predicted_rel`. Trang task lúc lại dùng `entities` / `relations`. Phải nộp thử ở phase dev để chốt định dạng.
- **Metric:** micro P/R/F1 khớp chính xác (exact match).
  - **NER:** đúng khi khớp đủ doc_id, begin, end, label.
  - **ERE:** đúng khi khớp hai span và nhãn quan hệ, chỉ tính quan hệ giữa các entity mình dự đoán.
  - Paper GSAP-ERE định nghĩa thêm:
    - RE: đúng span và nhãn quan hệ.
    - RE+: ngoài ra còn phải đúng cả loại entity, chặt hơn RE.
    - Bản "≈": cho phép span chồng lấn một phần.
  - Shared task dùng định nghĩa nào cho ERE: cần đối chiếu trên Codabench.

## 4. Kiến trúc model đã công bố

### GSAP-NER (EMNLP 2023 Findings): encoder fine-tune cho NER
- **Encoder đã thử:** SciBERT, SciDeBERTa-CS, RoBERTa-base, RoBERTa-large. Xử lý nested bằng các model riêng (chi tiết chưa kiểm chứng đầy đủ).
- **Exact F1 theo loại:**

| Loại | SciBERT | SciDeBERTa-CS | RoBERTa-B | RoBERTa-L |
|---|---|---|---|---|
| MLModel | 60.8 | **70.1** | 67.1 | 69.3 |
| MLModelGeneric | 68.0 | **70.1** | 68.7 | 68.6 |
| ModelArchitecture | 30.9 | **33.9** | 30.6 | 30.2 |
| Method | 44.7 | **47.6** | 46.0 | 47.3 |
| Task | 52.1 | **55.3** | 52.8 | 53.7 |

- SciDeBERTa-CS tốt nhất ở mọi loại trong bảng; tổng exact khoảng 64.6.

### GSAP-ERE (AAAI 2026): baseline cho ERE
**Kết quả trên test (micro-F1):**

| Hệ thống | Kiểu | NER | RE | RE+ |
|---|---|---|---|---|
| PL-Marker | Pipeline: NER trước, rồi phân loại quan hệ bằng marker | 72.6 | 41.4 | 36.3 |
| **HGERE** | Joint: span pruner + hypergraph neural network | **80.6** | **54.0** | **46.9** |
| Qwen2.5-32B | LLM prompting (NER 10-shot, RE 1-shot) | 42.0 | 7.2 | 7.2 |
| Qwen2.5-72B | LLM prompting | 44.4 | 10.1 | 8.2 |
| LLaMA3.1-70B | LLM prompting | 40.5 | 6.4 | 5.7 |

**Kiến trúc HGERE:**
1. **Encoder:** SciBERT (uncased) mã hóa câu.
2. **Span pruner:** liệt kê mọi n-gram ứng viên, một bộ phân loại nhị phân giữ lại các span có khả năng là entity (mục tiêu giữ ≥ 98% entity thật).
3. **Hypergraph GNN:** coi các span còn lại và các cặp span là nút. Các hyperedge nối entity với quan hệ để thông tin lan truyền qua lại, nhờ đó dự đoán loại entity và nhãn quan hệ **đồng thời**, nhất quán với nhau.

- **Chi phí:**
  - Một lần train khoảng 2.5 giờ (4× RTX 2080 Ti hoặc A40); 5 seed, độ lệch nhỏ (NER ±0.3, RE+ ±0.5).
  - LLM prompting chạy 12.5 giờ trên 10 bài test, so với 4 phút của model fine-tune.

### Pipeline `gsapere` của ban tổ chức (MIT, đã công khai)
- **Mã nguồn:** bản fork của HGERE, 3 bước: rule-based pre-filter (bỏ span chắc chắn không phải entity) → span pruner → HGERE.
- **Model train sẵn trên Hugging Face:** `gesis/gsap-ere-prune-rules`, `gesis/gsap-ere-pruner`, `gesis/gsap-ere-hgere`, encoder `allenai/scibert_scivocab_uncased`.
- **Cấu hình train:** lr 1e-5, 8 epoch, batch 21, fp16, max length 512, Python 3.10, khoảng 24 GB VRAM. Hai GPU T4 có 16 GB mỗi cái, nên phải giảm batch hoặc dùng gradient accumulation.

## 5. Bài học rút ra
- **Fine-tune ăn đứt LLM prompting:** RE+ 46.9 so với 8.2. Không nên làm LLM thuần cho ERE; LLM chỉ hợp làm bộ kiểm tra hoặc xếp hạng lại sau model fine-tune.
- **Loại khó vốn đã khó với con người:** ModelArchitecture và Method có độ đồng thuận annotator thấp, nên trần điểm cũng thấp.
- **Joint tốt hơn pipeline:** HGERE hơn PL-Marker khoảng 10 điểm RE+.
- **Baseline mạnh nhất khả thi:** fine-tune lại `gsapere` trên train của shared task.
  - Nhưng xem rủi ro nhiễm test trong `data.md`: model `gesis/gsap-ere-*` train trên 80 bài GSAP. Nếu test IE4ML trùng các bài đó thì không được dùng checkpoint này làm khởi tạo, cần hỏi BTC.
- **Hướng có tính mới:** ngữ cảnh mức tài liệu hoặc coreference (paper ghi là future work), và encoder mạnh hơn SciBERT (SciDeBERTa-CS) trong khung HGERE.
