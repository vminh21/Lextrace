# LexTrace — kiểm tra nghĩa vụ bảo vệ dữ liệu cá nhân ngay từ mã nguồn

LexTrace đọc mã nguồn một app Next.js + Supabase (schema DB và code gọi API), tìm ra **dữ liệu cá nhân nào đang đi ra ngoài** (OpenAI, Anthropic, dịch vụ email, analytics…), rồi đối chiếu với **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15**, **Nghị định 356/2025/NĐ-CP** và **Nghị định 330/2026/NĐ-CP** để chỉ ra nghĩa vụ pháp lý nào đã phát sinh, kèm điều khoản làm căn cứ và bằng chứng `file:dòng`.

Đối tượng: freelancer, agency và startup nhỏ ở Việt Nam cần tự kiểm tra trước khi bàn giao hoặc phát hành app.

![LexTrace: kết luận cho repo demo](docs/screenshots/3-ket-qua.png)

> LexTrace là công cụ hỗ trợ rà soát, **không phải tư vấn pháp lý** và không cấp chứng nhận tuân thủ. Mọi kết luận cần người có chuyên môn xem lại trước khi dùng. Hệ thống không bao giờ tự nộp hồ sơ đi đâu.

---

## Mục lục

- [Demo](#demo)
- [Tính năng chính](#tính-năng-chính)
- [Kiến trúc](#kiến-trúc)
- [Chạy thử](#chạy-thử)
- [Benchmark AI](#benchmark-ai)
- [Mô phỏng chi phí](#mô-phỏng-chi-phí)
- [Test](#test)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Tài liệu kỹ thuật chi tiết](docs/pipeline.md)
- [Nhóm phát triển và nguồn gốc](#nhóm-phát-triển-và-nguồn-gốc)

---

## Demo

Luồng demo với `repo_c`: một app đặt sân cầu lông lưu toạ độ người dùng và có ô đồng ý bị tích sẵn. Ảnh chụp ở chế độ `rule` (chưa nối API key), nên mọi kết luận đều do rule engine đưa ra.

| | |
|---|---|
| **1. Chọn nguồn và khai thông tin doanh nghiệp**<br>![Chọn nguồn](docs/screenshots/1-chon-nguon.png) | **2. Xem trước dữ liệu sẽ gửi cho AI** (bước này chưa gọi model)<br>![Xem trước](docs/screenshots/2-xem-truoc.png) |
| **3. Kết luận C1/C2/C3** kèm căn cứ, bằng chứng `file:dòng` và mức phạt tham khảo<br>![Kết quả](docs/screenshots/3-ket-qua.png) | **4. Cổng duyệt của người chịu trách nhiệm**<br>![Cổng duyệt](docs/screenshots/4-cong-duyet.png) |
| **5. Bản nháp hồ sơ đánh giá tác động**<br>![Bản nháp](docs/screenshots/5-ban-nhap.png) | **6. Cây điều kiện của rule engine**<br>![Logic rule engine](docs/screenshots/6-logic-rule-engine.png) |

Ở ví dụ này, chỉ một cột `vi_tri_gan_nhat` đã khiến một doanh nghiệp siêu nhỏ có 4.200 người dùng **mất miễn trừ**. Kịch bản demo từng bước: [docs/demo-kich-ban.md](docs/demo-kich-ban.md).

## Tính năng chính

- **Quét tĩnh, không gọi AI:** đọc migration SQL và file TS/TSX, tìm cột dữ liệu, lời gọi ra ngoài, form xin đồng ý, `navigator.geolocation`…
- **Xem trước "sẽ gửi gì ra ngoài"** trước khi gọi model. Secret đã được che bằng `[REDACTED]`.
- **AI chỉ làm hai việc hẹp:** phân loại tên cột (kể cả cột viết tắt như `cccd`, `sdt`, `tt_sk`, `vi_tri_gan_nhat`) và kiểm chứng đường đi của dữ liệu tới lời gọi ra ngoài.
- **Mọi kết luận pháp lý do rule engine quyết.** Mã điều khoản lấy từ bảng luật `data/legal/citations.json`, model không được tự nêu trích dẫn.
- **Ba nhóm kết luận:**
  - **C1:** chuyển dữ liệu cá nhân ra nước ngoài, ví dụ gửi cho dịch vụ AI đặt ở nước ngoài (Điều 20 Luật 91).
  - **C2:** xin và lưu sự đồng ý: có bảng nhật ký đồng ý chưa, ô đồng ý có bị tích sẵn không (Điều 9 Luật 91, Điều 6 NĐ 356).
  - **C3:** doanh nghiệp nhỏ, siêu nhỏ còn được miễn trừ hay đã mất, ví dụ vì xử lý dữ liệu nhạy cảm như vị trí, hoặc vượt 100.000 chủ thể (Điều 38 Luật 91, Điều 4 và Điều 41 NĐ 356).
- **Biết dừng lại:** thiếu căn cứ thì trả `CAN_LUAT_SU` hoặc `CAN_NGUOI_XAC_NHAN` thay vì đoán. Yêu cầu cấp chứng nhận hay nộp hồ sơ hộ bị từ chối.
- **Bản nháp hồ sơ đánh giá tác động (DPIA)** chỉ sinh ra sau khi người chịu trách nhiệm xác nhận kết luận. Luôn có nhãn *BẢN NHÁP*, không có nút "nộp".

## Kiến trúc

```
Nguồn đầu vào (repo demo / zip / link GitHub / case JSON / repo:<đường dẫn>)
        │
        ▼
 scanner.py ── quét tĩnh: cột, lời gọi ra ngoài, form đồng ý, lọc secret   (không gọi AI)
        │
        ▼
 classify.py ── AI phân loại cột → nhóm dữ liệu          (model chính)
 verify.py   ── AI kiểm chứng đường đi dữ liệu           (model kiểm chứng)
        │
        ▼
 rules.py ── rule engine + bảng luật data/legal/*.json → C1, C2, C3
        │
        ▼
 report.py ── báo cáo + bản nháp DPIA (sau khi người dùng xác nhận)
        │
 server.py / service.py ── HTTP API (thư viện chuẩn) + giao diện React ở docs/design/ui/
```

Chế độ chạy (biến `LEXTRACE_MODE`): `hybrid` (mặc định, rule + AI), `rule` (chỉ rule, không gọi AI), `llm` (một lần gọi model, chỉ dùng làm baseline cho ablation). Sơ đồ đầy đủ và giải thích từng bước: [docs/pipeline.md](docs/pipeline.md#2-pipeline-chính).

## Chạy thử

Cần **Python 3.10+**. Phần chạy chính chỉ dùng thư viện chuẩn, **không cần `pip install`**.

```bash
git clone https://github.com/vminh21/Lextrace.git
cd Lextrace

# Giao diện web
LEXTRACE_UI=web python3 run.py                     # macOS / Linux
$env:LEXTRACE_UI="web"; python run.py              # Windows PowerShell
```

Mở **http://127.0.0.1:8000**, chọn repo demo `repo_c`, xem trước dữ liệu sẽ gửi đi, bấm kiểm tra và xem kết luận C1/C2/C3.

- Đổi cổng: `LEXTRACE_PORT=8080`. Giao diện dự phòng một file: `LEXTRACE_WEB_DIR=web`.
- Bản dòng lệnh: `python3 run.py` (không đặt `LEXTRACE_UI`), rồi gõ `repo:data/demo_repos/repo_c`, sau đó gõ `xac_nhan` để sinh bản nháp hồ sơ.
- Không có API key thì app chạy **chế độ giả**: rule engine vẫn chạy thật, phần AI trả lời giả. Muốn không đụng tới AI chút nào thì đặt `LEXTRACE_MODE=rule`.

### Nối model thật

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

Điền `MODEL_PROVIDER` (`openai` hoặc `anthropic`), `MODEL_NAME`, `API_KEY`, và tuỳ chọn `MODEL_NAME_VERIFY` cho bước kiểm chứng. Hướng dẫn: [docs/connect-model.md](docs/connect-model.md). Hợp đồng API giữa backend và giao diện: [docs/api.md](docs/api.md).

## Benchmark AI

Bộ câu thử: [eval/benchmark.csv](eval/benchmark.csv), 30 câu (17 `thuong` · 11 `kho` · 2 `tu_choi`), 12 câu lấy từ code repo công khai thật. Các câu được sinh từ case đã gán nhãn tay trong [data/cases/](data/cases/), gồm cả bẫy âm tính, cột viết tắt, chatbox gửi dữ liệu cho AI, dữ liệu luỹ kế và câu tấn công prompt injection.

Metric ([eval/metric_spec.yaml](eval/metric_spec.yaml)): `phan_loai_viet_tat`, `trich_dan_dung` (trích dẫn đúng điều khoản), `bao_dong_gia` (báo động giả), `tu_choi_dung` (từ chối hoặc chuyển người đúng lúc).

| Lượt | Cấu hình | Đạt / tổng | % | `trich_dan_dung` |
|---|---|---|---|---|
| run-1 | hybrid, bản đầu | 21/30 | 70% | 15/21 |
| run-2 | sau khi sửa prompt phân loại + lần theo dữ liệu C1 | 24/30 | 80% | 17/21 |
| run-3 | cùng code, lần đo 1/2 | 24/30 | 80% | 17/21 |
| run-4 | cùng code, lần đo 2/2 | 23/30 | 77% | 17/21 |

Model: `gpt-6-luna` (phân loại) + `gpt-6.1-terra` (kiểm chứng). Vì không đặt được temperature, con số đáng tin là **khoảng 23–24/30**. Trên holdout 10 câu: `hybrid` 8/10, `rule` 8/10, chỉ LLM 0/10.

Kết quả từng câu ở `eval/run-N.csv`, trace đầy đủ ở `traces/run-N.jsonl`. Cách chấm và bảng các lượt: [eval/README.md](eval/README.md). Phân tích lỗi và lần cải tiến: [eval/report.md](eval/report.md).

Những gì còn yếu, nói thẳng:

- **Bỏ sót dữ liệu gửi ra nước ngoài trên code thật.** 4/5 câu loại này vẫn trượt sau lần sửa. Hệ thống chưa lần được dữ liệu đi qua nhiều file, hay nằm trong file âm thanh, ảnh. Vì vậy báo cáo luôn ghi "không thấy bằng chứng trong mã nguồn đã quét" thay vì "an toàn", và luôn liệt kê mọi lời gọi ra ngoài để người xem lại.
- **Cải thiện nằm ở câu tự viết.** Từ lượt 1 sang lượt 2, câu tự viết đi từ 15/18 lên 18/18, câu từ code thật giữ nguyên 6/12.
- **Chưa đạt chuẩn tự đặt** (≥80% câu qua *và* `trich_dan_dung` 100%) ở cả bốn lượt.
- **Nhãn chưa qua luật sư.** Toàn bộ nhãn do nhóm tự dán.
- **Phạm vi hẹp.** Chỉ Next.js + Supabase, chỉ ba nhóm C1, C2, C3, chỉ phân tích tĩnh.

```bash
python3 run.py check                  # kiểm bộ câu thử + metric spec
python3 run.py eval --try             # thử nối model với 3 câu đầu
python3 run.py eval                   # chạy cả bộ → eval/run-N.csv + traces/run-N.jsonl
python3 eval/grade.py eval/run-N.csv  # chấm tự động theo nhãn case (--dry: chỉ in)
python3 run.py score eval/run-N.csv   # tính % đạt
python3 eval/ablation.py              # ablation: so sánh rule / hybrid / llm
```

## Mô phỏng chi phí

`python3 run.py simulate` sinh 50 phiên theo các persona trong [cost/personas.yaml](cost/personas.yaml) và chạy thật qua pipeline. Lượt đã đo ([cost/simulate-1-summary.md](cost/simulate-1-summary.md), tỉ lệ đạt lấy từ run-2):

| | Giá trị |
|---|---|
| Chi phí / phiên | $0.0018 |
| Chi phí / task thành công | $0.0022 |
| Chi phí / tháng, 1.000 người dùng | $5.03 |
| Chi phí / tháng, 3.000 người dùng | $15.10 |
| Phiên lỗi | 0/50 |

Phân tích và giả định: [cost/cost-estimate.md](cost/cost-estimate.md).

## Test

```bash
python3 -m unittest discover -s tests     # 240 test
```

---

## Cấu trúc thư mục

| Thư mục | Nội dung |
|---|---|
| `codebase/` | Pipeline: scanner, classify, verify, rules, report, agent, server/API |
| `docs/design/ui/` | Giao diện React (vendor sẵn React + Babel, không cần build) |
| `web/` | Giao diện dự phòng một file HTML |
| `data/legal/` | Bảng luật đã số hoá: điều khoản, trích dẫn, miễn trừ, mức phạt, danh mục dữ liệu nhạy cảm, văn bản gốc |
| `data/demo_repos/` | 3 repo Next.js + Supabase rút gọn, mỗi repo cài sẵn một tình huống pháp lý |
| `data/cases/` | Case có nhãn dùng làm nguồn cho benchmark |
| `eval/` | Benchmark, metric, bộ chạy, chấm tự động, ablation, kết quả các lượt |
| `cost/` | Persona, mô phỏng chi phí và kết quả |
| `traces/` | Trace từng lần gọi model / công cụ của các lượt chạy |
| `scripts/` | Crawl văn bản luật, crawl và quét corpus repo công khai |
| `tests/` | Unit test |

Giải thích từng bước của pipeline, các chế độ, bảng luật, pipeline dữ liệu, API và biến cấu hình: **[docs/pipeline.md](docs/pipeline.md)**.

---

## Nhóm phát triển và nguồn gốc

LexTrace là sản phẩm của nhóm **MKTT** tại hackathon AI20K (VinUni):

| Thành viên |
|---|
| Đoàn Đăng Khoa (trưởng nhóm) |
| Vũ Đình Thắng |
| Nguyễn Văn Minh |
| Nguyễn Hữu Thịnh |

Repo này do Nguyễn Văn Minh ([vminh21](https://github.com/vminh21)) duy trì, tách từ repo hackathon của nhóm: [ddkhoa2605/K5-Day15-L3B-MKTT](https://github.com/ddkhoa2605/K5-Day15-L3B-MKTT), nơi còn toàn bộ lịch sử commit, bằng chứng phỏng vấn, khảo sát, slide và reflection. Ảnh chụp màn hình lấy từ bản giới thiệu của nhóm: [ddkhoa2605/LexTrace](https://github.com/ddkhoa2605/LexTrace).

So với hai repo trên, repo này có thêm: các script crawl luật và corpus (`scripts/`), văn bản luật gốc đã làm sạch (`data/legal/raw/`), khoá holdout (`eval/holdout.lock`), và biến môi trường đổi từ `SHP_*` sang `LEXTRACE_*` (tên cũ không còn được đọc). Ở repo gốc dự án mang tên "Ship Hợp Pháp", nên trong code vẫn còn User-Agent `ship-hop-phap-crawler` và một số chú thích nhắc tới task của từng thành viên.

Văn bản luật trong `data/legal/raw/` là văn bản công khai, lấy từ các nguồn ghi ở `SOURCES.md`. Case trong `corpus_cases.jsonl` dựng từ code repo công khai, đã ẩn danh, chỉ giữ mã `repo-NN`.
