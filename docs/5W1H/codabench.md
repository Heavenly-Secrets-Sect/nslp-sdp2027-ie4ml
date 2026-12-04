# Codabench: IE4ML 2027

> Status: DRAFT (2026-12-04). Giải thích Codabench và lý do phải đăng ký. Phase và trạng thái duyệt lấy từ Codabench public API.

## Codabench là gì?
Codabench (https://www.codabench.org) là nền tảng mã nguồn mở để tổ chức cuộc thi và benchmark machine learning, phiên bản kế tiếp của CodaLab Competitions. Các shared task NLP (SemEval, NSLP-SDP...) dùng nó để:
- **Phát dữ liệu** qua tab Files (một số task chỉ phát dữ liệu ở đây).
- **Chấm điểm tự động:** đội thi upload file dự đoán, server chạy scoring script với gold ẩn và trả kết quả.
- **Chia phase:** ví dụ Development (nộp thử) và Evaluation (nộp chính thức), mỗi phase có giờ mở và đóng riêng.
- **Giới hạn số lần nộp** để tránh dò đáp án.
- **Leaderboard** và **forum** để hỏi đáp với ban tổ chức.

## Tại sao phải đăng ký?
1. **Được xếp hạng chính thức:** hệ thống chỉ được tính khi nộp qua Codabench từ một tài khoản đã được nhận vào cuộc thi.
2. **Lấy dữ liệu:** với một số task, dữ liệu chỉ có trong tab Files sau khi đăng nhập.
3. **Xem thông tin chỉ dành cho người tham gia:** định dạng file nộp, số lần nộp tối đa, cách tính metric chính xác.
4. **Nộp thử sớm** để kiểm tra định dạng trước hạn chót.
5. **Điều kiện cho system paper:** ban tổ chức thường chỉ nhận system paper từ đội có kết quả chính thức.

## Cách đăng ký
1. Tạo tài khoản tại https://www.codabench.org.
2. Mở trang cuộc thi (link bên dưới), vào tab "My Submissions" hoặc "Participate", đồng ý điều khoản và bấm đăng ký.
3. Nếu cuộc thi cần duyệt thủ công, chờ ban tổ chức chấp nhận rồi mới nộp được.
4. Mỗi đội thống nhất một tài khoản nộp bài; giữ lịch sử nộp gọn và đúng giới hạn.

> Không ghi tài khoản, email hay mật khẩu vào repo này (repo public).

## Thông tin riêng cho IE4ML (Codabench API, 2026-12-04)
| Mục | Giá trị |
|---|---|
| Cuộc thi | IE4ML 2027, https://www.codabench.org/competitions/18734/ |
| Duyệt đăng ký | **Tự động** (`registration_auto_approve = True`) |
| Dữ liệu | **Chỉ có trên Codabench** (tab Files, cần đăng nhập): `train.jsonl`, `validation.jsonl`, test inputs |
| Nộp bài | NER và ERE là hai task riêng, nộp riêng |

| Phase | Start (UTC) | End (UTC) | GMT+7 |
|---|---|---|---|
| ERE - Development | 2026-11-30 23:00 | 2026-12-25 23:00 | đến 26/12 06:00 |
| NER - Development | 2026-12-01 00:00 | 2026-12-28 00:00 | đến 28/12 07:00 |
| ERE - Evaluation | 2026-12-25 23:00 | 2027-01-04 22:59 | 26/12 06:00 → 05/01 05:59 |
| NER - Evaluation | 2026-12-27 22:00 | 2027-01-04 21:59 | 28/12 05:00 → 05/01 04:59 |

- Dùng phase Development để nộp thử, vì trang task mô tả định dạng nộp không nhất quán.
- Link code công khai bắt buộc trước 04/01/2027.
