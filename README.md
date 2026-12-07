# LexTrace - Kiểm tra nghĩa vụ bảo vệ dữ liệu cá nhân ngay từ mã nguồn

LexTrace đọc mã nguồn của một ứng dụng web (schema DB + code gọi API), tìm ra **dữ liệu cá nhân nào đang đi ra ngoài** (OpenAI, dịch vụ bên thứ ba…), rồi đối chiếu với **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15**, **Nghị định 356/2025** và **Nghị định 330/2026** để chỉ ra nghĩa vụ pháp lý nào đã phát sinh, kèm căn cứ điều khoản và bằng chứng `file:dòng`.

Đối tượng: freelancer, agency và startup nhỏ ở Việt Nam cần tự kiểm tra trước khi bàn giao hoặc phát hành app.

![LexTrace: kết luận cho repo demo](docs/screenshots/3-ket-qua.png)

---

## Demo

Luồng demo với `repo_c`: một app đặt sân cầu lông lưu toạ độ người dùng và có ô đồng ý bị tích sẵn. Ảnh chụp ở chế độ `rule` (chưa nối API key), nên mọi kết luận đều do rule engine đưa ra.

| | |
|---|---|
| **1. Chọn nguồn và khai thông tin doanh nghiệp**<br>![Chọn nguồn](docs/screenshots/1-chon-nguon.png) | **2. Xem trước dữ liệu sẽ gửi cho AI** (bước này chưa gọi model)<br>![Xem trước](docs/screenshots/2-xem-truoc.png) |
| **3. Kết luận C1/C2/C3** kèm căn cứ, bằng chứng `file:dòng` và mức phạt tham khảo<br>![Kết quả](docs/screenshots/3-ket-qua.png) | **4. Cổng duyệt của người chịu trách nhiệm**<br>![Cổng duyệt](docs/screenshots/4-cong-duyet.png) |
| **5. Bản nháp hồ sơ đánh giá tác động**<br>![Bản nháp](docs/screenshots/5-ban-nhap.png) | **6. Cây điều kiện của rule engine**<br>![Logic rule engine](docs/screenshots/6-logic-rule-engine.png) |

Ở ví dụ này, chỉ một cột `vi_tri_gan_nhat` đã khiến doanh nghiệp siêu nhỏ có 4.200 người dùng **mất miễn trừ**.

## Tính năng chính

- **Quét tĩnh, không gọi AI:** đọc migration SQL, file TS/TSX, phát hiện cột dữ liệu, lời gọi ra ngoài, form xin đồng ý, `navigator.geolocation`…
- **Xem trước "sẽ gửi gì ra ngoài"** trước khi gọi model (secret đã được che).
- **AI chỉ làm 2 việc hẹp:** phân loại tên cột (kể cả cột viết tắt như `cccd`, `sdt`, `vi_tri_gan_nhat`) và kiểm chứng đường đi của dữ liệu.
- **Mọi kết luận pháp lý do rule engine quyết**, mã điều khoản lấy từ bảng luật `data/legal/citations.json`, không để model tự bịa trích dẫn.
- **Ba nhóm kết luận:**
  - **C1:** chuyển dữ liệu cá nhân ra nước ngoài, ví dụ gửi cho dịch vụ AI đặt ở nước ngoài (Điều 20 Luật 91)
  - **C2:** xin và lưu sự đồng ý: có bảng nhật ký đồng ý chưa, ô đồng ý có bị tích sẵn không (Điều 9 Luật 91, Điều 6 NĐ 356)
  - **C3:** doanh nghiệp nhỏ / siêu nhỏ còn được miễn trừ hay đã mất miễn trừ, ví dụ vì xử lý dữ liệu nhạy cảm như vị trí (Điều 38 Luật 91, Điều 41 NĐ 356)
- **Bản nháp hồ sơ đánh giá tác động (DPIA)** sau khi người dùng xác nhận kết luận. Luôn có nhãn *BẢN NHÁP*, không có nút "nộp".

## Kiến trúc

```
Nguồn đầu vào (repo demo / zip / link GitHub / case JSON)
        │
        ▼
 scanner.py ── quét tĩnh: cột, lời gọi ra ngoài, form đồng ý   (không gọi AI)
        │
        ▼
 classify.py ── AI phân loại cột → nhóm dữ liệu (model chính)
 verify.py   ── AI kiểm chứng đường đi dữ liệu (model kiểm chứng)
        │
        ▼
 rules.py ── rule engine + bảng luật data/legal/*.json → C1, C2, C3
        │
        ▼
 report.py ── báo cáo + bản nháp DPIA
        │
 server.py / service.py ── HTTP API (thư viện chuẩn) + giao diện React ở docs/design/ui/
```

Chế độ chạy (biến `SHP_MODE`): `hybrid` (mặc định: rule + AI), `rule` (chỉ rule, không gọi AI), `llm` (chỉ một lần gọi model, dùng làm baseline cho ablation).

## Chạy thử

Cần **Python 3.10+**. Phần chạy chính **không cần `pip install`**, chỉ dùng thư viện chuẩn.

```bash
git clone https://github.com/vminh21/Lextrace.git
cd Lextrace

# 1) Giao diện web (UI/UX demo)
#    macOS/Linux:
SHP_UI=web python3 run.py
#    Windows PowerShell:
$env:SHP_UI="web"; python run.py
```

Mở **http://127.0.0.1:8000**, chọn repo demo `repo_c` (app đặt sân cầu lông có nút "Tìm sân gần nhất"), xem trước dữ liệu sẽ gửi đi, bấm kiểm tra và xem kết luận C1/C2/C3.

- Đổi cổng: `SHP_PORT=8080`. Giao diện dự phòng một file: `SHP_WEB_DIR=web`.
- Bản dòng lệnh: `python run.py` (không đặt `SHP_UI`).
- Không có API key thì app chạy **chế độ giả** (rule engine vẫn chạy thật, phần AI trả lời giả). Kịch bản demo chi tiết: [docs/demo-kich-ban.md](docs/demo-kich-ban.md).

### Nối model thật

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

Điền `MODEL_PROVIDER` (`openai` hoặc `anthropic`), `MODEL_NAME`, `API_KEY`, và tuỳ chọn `MODEL_NAME_VERIFY` cho bước kiểm chứng. Hướng dẫn: [docs/connect-model.md](docs/connect-model.md). Hợp đồng API giữa backend và giao diện: [docs/api.md](docs/api.md).

## Benchmark AI

Bộ câu thử: [eval/benchmark.csv](eval/benchmark.csv), 30 câu (17 `thuong` · 11 `kho` · 2 `tu_choi`), 12 câu lấy từ repo công khai thật. Các câu được sinh từ 60 case đã gán nhãn tay trong [data/cases/](data/cases/). Bộ câu gồm cả bẫy âm tính, cột viết tắt, chatbox gửi dữ liệu cho AI, dữ liệu luỹ kế và câu tấn công prompt injection.

Metric ([eval/metric_spec.yaml](eval/metric_spec.yaml)): `phan_loai_viet_tat`, `trich_dan_dung` (trích dẫn đúng điều khoản), `bao_dong_gia` (báo động giả), `tu_choi_dung` (từ chối đúng khi yêu cầu ngoài phạm vi).

| Lượt | Cấu hình | Đạt / tổng | % |
|---|---|---|---|
| run-1 | hybrid, bản đầu | 21/30 | 70% |
| run-2 | sau khi sửa prompt phân loại + lần theo dữ liệu C1 | 24/30 | 80% |
| run-3 | cùng code, lần đo 1/2 | 24/30 | 80% |
| run-4 | cùng code, lần đo 2/2 | 23/30 | 77% |

Model: `gpt-6-luna` (phân loại) + `gpt-6.1-terra` (kiểm chứng). Chi tiết từng lượt, cách chấm và các lỗi còn lại: [eval/README.md](eval/README.md). Kết quả từng câu ở `eval/run-N.csv`, trace đầy đủ ở `traces/run-N.jsonl`.

```bash
python run.py check                  # kiểm bộ câu thử + metric spec
python run.py eval --try             # thử nối model với 3 câu đầu
python run.py eval                   # chạy cả bộ → eval/run-N.csv + traces/run-N.jsonl
python run.py score eval/run-3.csv   # tính % đạt
python eval/grade.py eval/run-3.csv  # chấm tự động theo nhãn case (--dry: chỉ in)
python eval/ablation.py              # ablation: so sánh rule / hybrid / llm
```

## Mô phỏng chi phí

`python run.py simulate` sinh 50 phiên theo các persona trong [cost/personas.yaml](cost/personas.yaml) và chạy thật qua pipeline. Kết quả đo được ([cost/simulate-1-summary.md](cost/simulate-1-summary.md)): khoảng **$0.0018 / phiên** và **~$5 / tháng cho 1.000 người dùng**. Phân tích: [cost/cost-estimate.md](cost/cost-estimate.md).

## Test

```bash
python -m unittest discover -s tests     # 240 test
```

## Cấu trúc thư mục

| Thư mục | Nội dung |
|---|---|
| `codebase/` | Pipeline: scanner, classify, verify, rules, report, agent, server/API |
| `docs/design/ui/` | Giao diện React (vendor sẵn React + Babel, không cần build) |
| `web/` | Giao diện dự phòng một file HTML |
| `data/legal/` | Bảng luật đã số hoá: điều khoản, trích dẫn, miễn trừ, mức phạt, danh mục dữ liệu nhạy cảm |
| `data/demo_repos/` | 3 repo Next.js + Supabase rút gọn, mỗi repo cài sẵn một tình huống pháp lý |
| `data/cases/` | 60 case có nhãn dùng làm nguồn cho benchmark |
| `eval/` | Benchmark, metric, bộ chạy, chấm tự động, ablation, kết quả các lượt |
| `cost/` | Persona và mô phỏng chi phí |
| `traces/` | Trace từng lần gọi model / công cụ của các lượt chạy |
| `tests/` | Unit test |

## Lưu ý

LexTrace là **công cụ hỗ trợ rà soát**, không phải tư vấn pháp lý và không cấp chứng nhận tuân thủ. Mọi kết luận cần người có chuyên môn xem lại trước khi dùng.

## Nhóm phát triển (MKTT)

| Thành viên |
|---|
| Đoàn Đăng Khoa (trưởng nhóm) |
| Vũ Đình Thắng | 
| Nguyễn Văn Minh | 
| Nguyễn Hữu Thịnh | 
