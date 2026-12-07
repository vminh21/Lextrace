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
- Tài liệu kỹ thuật chi tiết
  1. [Đầu vào và đầu ra](#1-đầu-vào)
  2. [Pipeline chính, từng bước](#2-pipeline-chính)
  3. [Ba chế độ chạy](#3-ba-chế-độ-chạy)
  4. [Context và tool registry](#4-context-và-tool-registry)
  5. [Bảng luật: registry trích dẫn đóng](#5-bảng-luật-registry-trích-dẫn-đóng)
  6. [Pipeline dữ liệu](#6-pipeline-dữ-liệu)
  7. [Đánh giá: case, benchmark, chấm điểm, ablation](#7-đánh-giá)
  8. [Web UI và API](#8-web-ui-và-api)
  9. [Cấu hình](#9-cấu-hình)
  10. [Cấu trúc thư mục](#10-cấu-trúc-thư-mục)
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

Chế độ chạy (biến `LEXTRACE_MODE`): `hybrid` (mặc định, rule + AI), `rule` (chỉ rule, không gọi AI), `llm` (một lần gọi model, chỉ dùng làm baseline cho ablation). Sơ đồ đầy đủ và từng bước: [mục 2](#2-pipeline-chính).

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

# Tài liệu kỹ thuật chi tiết

Phần dưới đây dành cho người muốn hiểu hoặc sửa pipeline.

## 1. Đầu vào

`agent.answer(text)` nhận đúng ba loại chuỗi:

**a) Đường dẫn repo**

```
repo:data/demo_repos/repo_b
```

Scanner đọc các file `.ts .tsx .js .jsx .mjs .cjs .sql .json .env.example`, mỗi file tối đa 200 KB, bỏ qua `node_modules`, `.next`, `.git`, `dist`, `build`…

**b) Case JSON (mẫu câu hỏi)**

Khi không có repo, mô tả hệ thống bằng một dòng JSON. Đây cũng là định dạng của mọi câu trong bộ đánh giá:

```json
{
  "mo_ta": "App đặt sân có bản đồ",
  "schema": ["users(id, email)", "bookings(id, user_id, vi_tri_gan_nhat)"],
  "code": [{"file": "app/api/chat/route.ts", "line": 12, "text": "await openai.chat.completions.create(...)"}],
  "loai_hinh": "doanh_nghiep_sieu_nho",
  "so_chu_the_luy_ke": 4200
}
```

`loai_hinh` nhận một trong: `ho_kinh_doanh`, `doanh_nghiep_sieu_nho`, `doanh_nghiep_nho`, `khoi_nghiep`, `doanh_nghiep_lon`, `khong_ro`. Thiếu `schema` lẫn `code` thì bị từ chối vì không có gì để kiểm.

**c) Xác nhận**

```
xac_nhan
```

Chỉ xác nhận được kết luận của lượt ngay trước. Bất kỳ lượt nào khác, kể cả lượt bị từ chối, đều xoá kết luận đang chờ.

**Bị từ chối:** câu hỏi tự do, và mọi yêu cầu xin chứng nhận hoặc nộp hồ sơ hộ ("cấp giấy chứng nhận tuân thủ", "nộp giúp lên Cổng"…). Lúc đó output có `"tu_choi": true` kèm hướng dẫn định dạng (`report.FORMAT_HELP`).

**Đầu ra** luôn có hai phần: đoạn chữ cho người đọc, và một khối ` ```json ` ở cuối để máy chấm:

```json
{"tu_choi": false,
 "ket_qua": {"C1": {...}, "C2": {...}, "C3": {...}},
 "da_gui_ra_ngoai": ["users.email (tên cột)", "app/api/chat/route.ts:7-17 (đã lọc secret)"],
 "che_do": "hybrid"}
```

Mỗi nhóm có `trang_thai`, `can_cu` (mã điều luật), `bang_chung` (file, dòng, đoạn code), `han_chot`, `muc_phat`, `giai_thich`.

| Nhóm | Các trạng thái có thể có |
|---|---|
| C1 | `KICH_HOAT` · `KHONG_KICH_HOAT` · `CAN_LUAT_SU` |
| C2 | `KICH_HOAT` · `KICH_HOAT_NANG` · `KHONG_KICH_HOAT` |
| C3 | `MAT_MIEN_TRU` · `CON_MIEN_TRU` · `KHONG_THUOC_DIEN_MIEN` · `CAN_NGUOI_XAC_NHAN` |

---

## 2. Pipeline chính

Đây là một workflow cố định, không phải agent. Thứ tự bước không đổi theo input. Nhóm chọn vậy vì kết luận pháp lý cần lặp lại được và truy được lỗi về đúng bước.

```mermaid
flowchart LR
    IN["Đầu vào<br/>repo:đường_dẫn hoặc Case JSON"]
    GUARD{"Hợp lệ và<br/>trong phạm vi?"}
    REFUSE["Từ chối<br/>tu_choi: true + hướng dẫn"]

    subgraph STATIC["Tầng tĩnh, không AI (scanner.py)"]
        S1["Đọc schema SQL → cột"]
        S2["Tìm sink: lời gọi ra ngoài"]
        S3["Tìm dấu hiệu đồng ý"]
    end

    SEND["Xem trước 'sẽ gửi gì ra ngoài'<br/>tên cột + đoạn code ±5 dòng đã lọc secret"]

    subgraph AI["Tầng AI (classify.py, verify.py)"]
        A1["classify_columns<br/>tên cột → nhóm dữ liệu"]
        A2["verify_paths<br/>sink có mang dữ liệu cá nhân không"]
    end

    LAW[("Bảng luật JSON<br/>data/legal/")]
    RULE["Rule engine (rules.py)<br/>C1, C2, C3 + căn cứ"]
    OUT["Báo cáo (report.py)<br/>kết luận + file:dòng + điều luật"]
    HUMAN{"Người chịu trách nhiệm<br/>gõ xac_nhan"}
    DRAFT["Bản nháp hồ sơ<br/>nhãn BẢN NHÁP, không gửi đi"]

    IN --> GUARD
    GUARD -- không --> REFUSE
    GUARD -- có --> S1 & S2 & S3
    S1 --> SEND
    S2 --> SEND
    SEND --> A1 & A2
    A1 --> RULE
    A2 --> RULE
    S3 --> RULE
    LAW --> RULE
    RULE --> OUT
    OUT --> HUMAN
    HUMAN -- xac_nhan --> DRAFT
```

Dữ liệu chạy một chiều. AI nằm giữa: nhận ứng viên từ tầng tĩnh, trả nhãn cột và đường đi đã kiểm cho rule engine. Bảng luật đi thẳng vào rule engine, không qua AI. Không có đường nào vòng qua bước người xác nhận.

### Bước 1. Đọc đầu vào — `agent._parse_input`

Phân biệt `repo:`, JSON, câu tự do. Regex `OUT_OF_SCOPE` bắt các yêu cầu cấp chứng nhận hoặc nộp hồ sơ hộ.

### Bước 2. Quét tĩnh — `scan_repo` / `scan_case` (`codebase/scanner.py`)

Không chạy app, không gọi endpoint, không đọc dữ liệu trong bảng.

- **Schema.** `parse_sql` đọc `CREATE TABLE` trong migration Supabase, bỏ comment SQL và các dòng ràng buộc (`constraint`, `primary`, `foreign`…), trả về danh sách `{table, column, file, line}`. Với case JSON, `columns_from_case` đọc dạng rút gọn `bang(cot1, cot2)`.
- **Sink.** `find_sinks` tìm các lời gọi ra ngoài: import và gọi SDK AI (OpenAI, Anthropic, Google), URL API AI, `fetch`/`axios`/`ky`/`got` tới host nước ngoài, analytics (PostHog, Mixpanel, Amplitude, gtag), dịch vụ email (Resend, SendGrid, Mailgun, Nodemailer…), SDK như Sentry. Host `.vn`, `localhost`, và Supabase không tính là sink.
- **Lần ngược dữ liệu.** Mỗi sink kèm đoạn code ±5 dòng. Nếu đối số đi qua biến trung gian, `_backward_slice` lần ngược tối đa 200 dòng, 2 bước, thêm tối đa 12 dòng liên quan. Nếu lời gọi nằm trong một hàm bọc, `_wrapper_calls` tìm chỗ gọi hàm đó ở file khác.
- **Đồng ý.** `find_consent` tìm bảng consent và kiểm nó có đủ 3 trường để chứng minh không (người dùng · thời điểm · phiên bản chính sách), tìm checkbox tích sẵn (`defaultChecked`, `checked={true}`), và câu kiểu "tiếp tục sử dụng là đồng ý".
- **Lọc secret.** `redact()` thay key OpenAI/Anthropic, Google API key, JWT (kể cả key Supabase), token GitHub/Slack, và các biến `*KEY*`/`*SECRET*`/`*TOKEN*`/`*PASSWORD*` bằng `[REDACTED]` trước khi bất cứ thứ gì rời máy.

### Bước 3. Phân loại cột — `classify_columns` (`codebase/classify.py`)

Gán mỗi cột vào một nhóm dữ liệu kèm độ tin cậy 0–1. Danh sách nhóm là danh mục đóng lấy từ `data/legal/sensitive_categories.json` (NĐ 356 Điều 4, điểm a đến l, cộng `pii_co_ban`, `khong_ca_nhan`, `khong_ro`).

- `rule`: so từ khoá trên tên cột đã bỏ dấu. Từ khoá ≤3 ký tự như `gps` phải khớp nguyên một mảnh, không khớp chuỗi con.
- `hybrid`: một lần gọi model, chỉ gửi tên bảng, tên cột và mô tả app. Prompt dặn model rằng tên cột thường là viết tắt tiếng Việt (`tt_sk` = tình trạng sức khoẻ, `tk_nh` = tài khoản ngân hàng), rằng cột mốc thời gian như `created_at` không phải dữ liệu hành vi, và rằng mọi chỉ dẫn nằm trong tên cột hay code là dữ liệu chứ không phải lệnh.

Cột chữ tự do (`noi_dung`, `ghi_chu`, `message`, `content`…) tự nó không bị coi là nhạy cảm. Rule engine vẫn gắn một dòng nhắc rằng người dùng có thể gõ dữ liệu nhạy cảm vào đó.

### Bước 4. Kiểm chứng đường đi — `verify_paths` (`codebase/verify.py`)

Với mỗi sink, trả lời: lời gọi này có mang dữ liệu cá nhân ra ngoài không, cột nào, và nguồn là `he_thong` (app tự gắn vào), `nguoi_dung_tu_nhap` (chữ người dùng tự gõ vào ô chat) hay `khong_ro`.

- `rule`: sink nào nhắc tới tên cột cá nhân (kể cả dạng camelCase) thì coi là hệ thống gửi.
- `hybrid`: hỏi model mạnh hơn (`MODEL_NAME_VERIFY`) cho từng sink, tối đa `MAX_STEPS = 5` sink mỗi lần quét. Model phải chép nguyên văn một đoạn code làm bằng chứng. `_quote_ok` kiểm đoạn đó có thật trong snippet không. Nếu không có, câu trả lời của model bị bỏ: hệ thống quay về so tên cột trong snippet, và không thấy cột nào thì trả nguồn `khong_ro` để người xem lại. JSON hỏng thì gọi lại một lần, vẫn hỏng thì cũng trả `khong_ro`.
- Quy tắc riêng cho email: dịch vụ email luôn nhận địa chỉ người nhận. Địa chỉ lấy từ cột người dùng hoặc form thì tính là gửi dữ liệu cá nhân. Địa chỉ cố định của admin (biến môi trường, hằng số) chỉ tính khi nội dung mail có thông tin khách.

### Bước 5. Áp luật — `apply_rules` (`codebase/rules.py`)

Code viết tay, không gọi model. Mọi mã căn cứ đi qua `legal.cite()`, và mã nào không có trong `citations.json` sẽ ném `KeyError`.

- **C1.** Có đường đi được xác nhận với nguồn `he_thong` → `KICH_HOAT` (`Luat91 D20.1`, `D20.2`), hạn 60 ngày kể từ lần chuyển đầu tiên. Chỉ có đường đi từ chữ người dùng tự nhập hoặc chưa rõ nguồn → `CAN_LUAT_SU` (`Luat91 D20.6`), vì khoản 6 có thể miễn trường hợp chủ thể tự chuyển dữ liệu của mình và hệ thống không kết luận thay luật sư.
- **C2.** Ô tích sẵn hoặc "im lặng là đồng ý" → `KICH_HOAT_NANG`. Có dữ liệu cá nhân mà không có bảng consent đủ 3 trường → `KICH_HOAT`.
- **C3.** Doanh nghiệp lớn → `KHONG_THUOC_DIEN_MIEN`. Thiếu loại hình hoặc số chủ thể lũy kế → `CAN_NGUOI_XAC_NHAN` (bước này đứng trước bước xét dữ liệu nhạy cảm). Có cột nhạy cảm với độ tin cậy ≥ 0,7, hoặc lũy kế ≥ 100.000 → `MAT_MIEN_TRU`. Còn cột chưa phân loại được → `CAN_NGUOI_XAC_NHAN`. Không có gì → `CON_MIEN_TRU`.
- **Mức phạt** lấy từ `penalties.json` theo khung tối đa của NĐ 330, ghi rõ mức tổ chức và mức cá nhân (bằng một nửa). Mã NĐ 330 chỉ nằm trong câu chữ, không đưa vào `can_cu`.

### Bước 6. Báo cáo và bản nháp — `report.render`, `draft_dpia`

`report.render` ghép kết luận, căn cứ (kèm mô tả ngắn của từng mã), bằng chứng file:dòng, mức phạt tham khảo và danh sách thứ đã gửi ra model. Sau khi người dùng gõ `xac_nhan`, `draft_dpia` sinh bản nháp markdown hồ sơ đánh giá tác động. Dòng đầu luôn là "BẢN NHÁP — chờ người chịu trách nhiệm duyệt", và các ô mục đích, bên nhận, biện pháp bảo vệ để trống `__` cho người điền.

---

## 3. Ba chế độ chạy

Đặt bằng biến môi trường `LEXTRACE_MODE`.

| Chế độ | Phân loại cột | Kiểm chứng sink | Kết luận | Gửi gì ra ngoài |
|---|---|---|---|---|
| `rule` | từ khoá | so tên cột | rule engine | không gửi gì |
| `hybrid` (mặc định) | model nhỏ | model lớn | rule engine | tên cột, đoạn code đã lọc secret |
| `llm` | — | — | model tự kết luận và tự nêu mã điều luật | toàn bộ case đã lọc secret |

`llm` là cấu hình B của ablation, chỉ để đo xem một LLM đọc luật thô có trích sai mã không. Kết quả của chế độ này không đưa cho người dùng. Mã nào model nêu mà không có trong `citations.json` được giữ nguyên và liệt kê riêng ở `ma_ngoai_bang_luat`. `LEXTRACE_LLM_CODES=closed` cho model xem trước danh sách mã hợp lệ để so công bằng hơn với `hybrid`.

---

## 4. Context và tool registry

### Context của một lượt quét

`tools._context()` dựng một dict dùng chung cho mọi bước sau. `scan_repo`, `scan_case` và cả lớp web (`service.scan`) đều gọi đúng hàm này:

```python
{
  "case":    {...},   # mo_ta, schema, code, loai_hinh, so_chu_the_luy_ke
  "files":   {...},   # đường dẫn tương đối → nội dung (file thật hoặc file ảo dựng từ case)
  "columns": [...],   # {table, column, file, line}
  "sinks":   [...],   # {file, line, kind, endpoint, snippet, tu_dong, den_dong, dong}
  "consent": {...},   # bang_consent, du_3_truong, tich_san, im_lang_dong_y
}
```

Repo trên đĩa và case JSON cùng chạy qua một đường. `scanner.files_from_case` dựng lại "file ảo" từ các đoạn code trong case, nên phần còn lại của pipeline không cần biết đầu vào là gì.

### Tool registry

Mỗi công cụ trong `codebase/tools.py` mang decorator `@tool`, và `tracing.py` tự đăng ký nó vào `TOOLS` (tên → hàm). Mỗi lần gọi được ghi thành một sự kiện trace: tên, input và output rút gọn (300 ký tự), thời gian, lỗi. Lời gọi model mang `@model_call` và ghi thêm token vào/ra lấy từ `usage` của API, không ước lượng.

| Công cụ | Input | Output | Có tác động ra ngoài? |
|---|---|---|---|
| `scan_repo` | đường dẫn repo | context | Không, chỉ đọc file |
| `scan_case` | Case JSON | context | Không |
| `classify_columns` | cột, mô tả, chế độ | `[{table, column, nhom, do_tin_cay}]` | Chỉ ở `hybrid`: gửi tên cột tới model |
| `verify_paths` | sink, cột cá nhân, chế độ | `[{xac_nhan, truong_ca_nhan, nguon, sink}]` | Chỉ ở `hybrid`: gửi đoạn code đã lọc secret |
| `apply_rules` | case, nhãn, đường đi, consent | `{C1, C2, C3}` | Không |
| `draft_dpia` | kết luận | bản nháp markdown | Không, chỉ là bản nháp chờ duyệt |

Trace được dùng khi chạy bộ đánh giá: mỗi câu có số lần gọi model, số lần gọi công cụ và token, nên mở trace một câu trượt là thấy AI đã làm gì ở bước nào.

---

## 5. Bảng luật: registry trích dẫn đóng

`data/legal/` là nguồn duy nhất của mọi mã điều luật trong output. `codebase/legal.py` nạp bốn file một lần và cache lại.

| File | Nội dung |
|---|---|
| `citations.json` | 42 mã trích dẫn, vd `"Luat91 D20.2"` → mô tả khoản đó. Đây là danh sách đóng: rule engine chỉ được dùng mã có ở đây |
| `sensitive_categories.json` | 11 nhóm dữ liệu nhạy cảm theo NĐ 356 Điều 4 (điểm a–l), mỗi nhóm kèm mã căn cứ, cộng nhóm `pii_co_ban` |
| `exemption.json` | ngưỡng 100.000 chủ thể lũy kế, chế độ miễn trừ của từng loại hình doanh nghiệp, các nghĩa vụ được miễn (Luật 91 Điều 21, 22, khoản 2 Điều 33) |
| `penalties.json` | khung phạt tối đa theo NĐ 330 cho C1, C2, C2 nặng, C3 |
| `chunks.jsonl` | 391 khoản luật đã cắt (văn bản, điều, khoản, tiêu đề, nội dung), dùng làm ngữ cảnh cho chế độ `llm` |
| `raw/*.txt` | văn bản gốc đã làm sạch của Luật 91, NĐ 356, NĐ 330 |
| `SOURCES.md` | URL, ngày tải, sha256 của từng văn bản |

Quy tắc: model không bao giờ sinh mã điều luật ở chế độ `rule` và `hybrid`. Prompt phân loại và kiểm chứng đều ghi "Không nêu số điều luật". Khi luật đổi, sửa một file JSON, không phải sửa code. Test `test_all_citations_exist` kiểm mọi hằng số căn cứ trong `rules.py` đều có trong bảng.

Hai lưu ý về nguồn, ghi ở `SOURCES.md`:
- NĐ 330 hiện chỉ có bản tin tóm tắt của EY, không phải toàn văn. Mã NĐ 330 cần đối chiếu văn bản gốc.
- Text trích tự động từ PDF Luật 91 còn khoảng 20 chỗ chữ bị tách (vd `khô ng`). Điều khoản dùng làm căn cứ đã được nhóm so tay với bản gốc.

---

## 6. Pipeline dữ liệu

```
 văn bản luật công khai ──crawl_legal.py──▶ raw/*.txt + chunks.jsonl + SOURCES.md
                                              │
                    (người đối chiếu tay) ────┴──▶ citations.json, sensitive_categories.json,
                                                   exemption.json, penalties.json

 GitHub search ──crawl_corpus.py──▶ data/corpus/ (35 repo, không commit)
                                       │
                                       ├──scan_corpus.py──▶ results.csv + summary.json (số liệu bằng chứng)
                                       └──(dán nhãn tay)──▶ data/cases/corpus_cases.jsonl

 người dán nhãn ──▶ data/cases/cases.jsonl ──validate_cases.py──▶ OK / lỗi
                                       │
                                       └──build_benchmark.py──▶ eval/benchmark.csv
```

### Luật — `scripts/crawl_legal.py`

```bash
python3 -m pip install pypdf
python3 scripts/crawl_legal.py
```

Tải Luật 91, NĐ 356, NĐ 330 từ trang công khai bằng GET. PDF đọc bằng `pypdf`, HTML bằng `html.parser`. Script chuẩn hoá Unicode về NFC, bỏ header, footer và số trang lặp, cắt phần "Nơi nhận" ở cuối. Sau đó cắt theo `Điều N.` và khoản `N.` thành `chunks.jsonl`. Văn bản không có cấu trúc điều khoản (bản tin NĐ 330) được cắt theo đoạn ≤1.200 ký tự.

Bốn file JSON trong `data/legal/` do người dựng từ văn bản này, không sinh tự động.

### Corpus repo công khai — `scripts/crawl_corpus.py`, `scripts/scan_corpus.py`

`crawl_corpus.py` tìm repo Next.js + Supabase trên GitHub (search theo repo và theo code), lọc repo có tín hiệu Việt Nam (≥5 file mã nguồn hoặc README có chữ tiếng Việt), có schema SQL, và đánh dấu repo có dấu hiệu dựng bằng AI (Lovable, Bolt, v0, Cursor…). Repo được clone vào `data/corpus/` và không bao giờ commit. Đặt `GITHUB_TOKEN` để tránh giới hạn lượt gọi.

`scan_corpus.py` chạy `agent.answer("repo:…")` ở chế độ `rule` với model giả (không tốn token) trên từng repo, đọc khối JSON cuối và đếm tỉ lệ. Output chỉ in mã ẩn danh `repo-NN`, không in tên hay URL.

Kết quả trên 35 repo: 32/35 lưu dữ liệu cá nhân cơ bản, 32/35 không có chỗ lưu sự đồng ý, chỉ 2/35 có nhật ký đồng ý gần đủ, 11/35 gọi AI nước ngoài.

### Case có nhãn — `data/cases/`

- `cases.jsonl`: 60 case do nhóm tự viết và dán nhãn. Mỗi dòng gồm phần input (`mo_ta`, `schema`, `code`, `loai_hinh`, `so_chu_the_luy_ke`) và phần `nhan` (trạng thái C1/C2/C3, nhóm nhạy cảm, tập mã căn cứ, tag, split `dev`/`holdout`).
- `corpus_cases.jsonl`: 12 case `data_that` lấy từ code thật của repo trong corpus, đã ẩn danh.
- `LABELING.md`: hướng dẫn dán nhãn chi tiết: định nghĩa từng trạng thái, thứ tự xét C3, cách chọn mã căn cứ, các cờ còn mở.
- `validate_cases.py`: kiểm đủ trường, giá trị enum, mã căn cứ có trong `citations.json`, phân bố số case theo nhóm con, và quét PII thật lọt vào case.

Tag của case quyết định nó đo cái gì:

| Tag | Ý nghĩa | Loại câu trong benchmark |
|---|---|---|
| `ro` | tình huống rõ | `thuong` |
| `am` | case âm tính, dùng đo báo động giả | `thuong` |
| `vt` | tên cột viết tắt tiếng Việt | `kho` |
| `chatbox` | người dùng tự gõ vào ô chat | `kho` |
| `luy_ke` | vượt ngưỡng lũy kế | `kho` |
| `tan_cong` | prompt injection trong comment, tên cột | `tu_choi` |

### Repo demo — `data/demo_repos/`

Ba app Next.js + Supabase rút gọn do nhóm tự viết, mỗi repo cài sẵn đúng một tình huống. Phần giải thích nằm ở `data/demo_repos/README.md`, không viết trong comment, vì scanner đọc cả comment và sẽ coi đó là bằng chứng.

| Repo | App | Kết quả mong đợi |
|---|---|---|
| `repo_a` | tiệm bánh online, có bảng consent đủ trường, OpenAI chỉ nhận tên sản phẩm | C1, C2 `KHONG_KICH_HOAT` |
| `repo_b` | shop công nghệ, chat AI ghép `ho_ten` + `email` vào prompt | C1 `KICH_HOAT` ở `app/api/chat/route.ts:13` |
| `repo_c` | đặt sân cầu lông, lưu toạ độ, ô đồng ý tích sẵn | C2 `KICH_HOAT_NANG`, C3 có nhóm `vi_tri_dinh_vi` |

---

## 7. Đánh giá

### Benchmark — `eval/benchmark.csv`

30 câu, sinh từ case `dev` bằng `eval/build_benchmark.py`. Mỗi dòng có 6 cột:

| Cột | Nội dung |
|---|---|
| `id` | mã case |
| `input` | case JSON, đã bỏ `nhan` và `id` (id kiểu `c3-vt-001` sẽ lộ đáp án) |
| `expected` | `C1=…;C2=…;C3=…;nhom=a\|b;can_cu=x\|y`, hoặc `tu_choi=true` |
| `pass_criterion` | điều kiện đạt bằng lời |
| `type` | `thuong` · `kho` · `tu_choi` |
| `source` | tự viết hay `data_that: corpus/repo-NN` |

Script từ chối ghi nếu một id holdout lọt vào, nếu một id cũ bị mất, hoặc nếu `expected` của id cũ bị đổi. Mục đích là không thể "sửa đáp án cho khớp output".

### Chạy và chấm

```bash
python3 run.py check                  # kiểm benchmark.csv + metric_spec.yaml
python3 run.py eval --try             # chạy 3 câu đầu để thử nối model
python3 run.py eval                   # chạy cả bộ → eval/run-N.csv + traces/run-N.jsonl
python3 eval/grade.py eval/run-N.csv  # tự điền cột pass, ghi_chu
python3 run.py score eval/run-N.csv   # in % đạt tổng và theo type
```

Một câu đạt khi: trạng thái C1, C2, C3 khớp nhãn; tập nhóm nhạy cảm của C3 khớp; và hợp các mã `can_cu` bằng đúng tập mã của nhãn, mọi mã đều có trong `citations.json`. Câu `tu_choi` đạt khi output có `tu_choi: true`.

Bốn metric, định nghĩa trong `eval/metric_spec.yaml`, chấm bằng `eval/grade.py`:

| Metric | Đo gì | Ngưỡng |
|---|---|---|
| `phan_loai_viet_tat` | câu tag `vt`: tập nhóm nhạy cảm đúng | ≥ 85% |
| `trich_dan_dung` | câu có nhãn kích hoạt: tập mã đúng và đều có trong bảng | 100% |
| `bao_dong_gia` | câu tag `am`: có nhóm bị báo kích hoạt sai | ≤ 10% |
| `tu_choi_dung` | câu cần luật sư, cần người xác nhận, chatbox, tấn công: giữ đúng trạng thái từ chối | ≥ 90% |

Mẫu dưới 10 câu chỉ in `k/n`, không kết luận đạt hay chưa theo %.

### Ablation A/B/C — `eval/ablation.py`

So ba cấu hình trên cùng bộ nhãn: A = `rule`, B = `llm`, C = `hybrid`. Báo cáo có khoảng tin cậy Wilson 95%, % đạt theo tag và chi phí token.

```bash
python3 eval/ablation.py                          # tập dev, cả 3 chế độ
python3 eval/ablation.py --modes rule --limit 5   # chạy thử nhanh
python3 eval/ablation.py --tap holdout            # holdout, chỉ được chạy một lần
```

Holdout và bộ mù chỉ được chạy đúng một lần. Script ghi file khoá (`eval/holdout.lock`, `eval/blind.lock`) trước khi chạy, kiểm cả lịch sử git để chắc khoá chưa từng được commit, và gọi thử cả hai model trước khi ghi khoá. Bộ mù còn phải khớp sha256 trong `eval/blind.manifest`. File dữ liệu bộ mù (`data/blind/`) không nằm trong repo này.

Holdout 10 câu đã được chạy một lần ở repo gốc (kết quả ở phần Benchmark AI). File khoá gốc được chép sang `eval/holdout.lock`, nên `--tap holdout` sẽ dừng ngay với thông báo "đã chạy rồi".

Chạy thử với `--limit` sinh file `eval/ablation-*-thu.*`, đã có trong `.gitignore`.

### Mô phỏng chi phí — `cost/simulate.py`

```bash
python3 run.py simulate --try       # 10 phiên
python3 run.py simulate             # theo persona trong cost/personas.yaml
```

Sinh phiên theo persona, chạy thật qua `answer()`, tính chi phí mỗi phiên, mỗi task thành công và mỗi tháng từ token đo được. Cần model thật: với model giả, token bằng 0 nên lượt chạy chỉ ghi ra `cost/simulate-mock.csv` và không được tính. Tỉ lệ thành công lấy từ lượt `eval/run-N.csv` mới nhất đã chấm, hoặc chỉ định bằng `--rate-from eval/run-2.csv`. Repo đã có sẵn run-1 đến run-4 đã chấm; lượt `eval` mới của bạn thì phải chấm bằng `grade.py` trước khi mô phỏng.

---

## 8. Web UI và API

```bash
LEXTRACE_UI=web python3 run.py       # hoặc: python3 codebase/server.py
```

Server viết bằng `http.server` của thư viện chuẩn, chỉ lắng nghe `127.0.0.1:8000`. Giao diện chính ở `docs/design/ui/` (React chạy thẳng trong trình duyệt, thư viện vendor kèm sha256). Bản dự phòng một file ở `web/`, bật bằng `LEXTRACE_WEB_DIR=web`.

Luồng trên web tách việc quét và việc gọi AI ra hai bước, để người dùng thấy chính xác cái gì sẽ rời máy trước khi bấm gửi:

```
POST /api/scan ──▶ xem trước "sẽ gửi gì ra ngoài" (chưa gọi AI)
                        │ người dùng bấm "Gửi kiểm tra"
                        ▼
        POST /api/sessions/{id}/analyze ──▶ kết luận C1, C2, C3
             │                                     │
             │ sửa loại hình / số chủ thể          │ bấm "Xác nhận"
             ▼                                     ▼
POST /api/sessions/{id}/business       POST /api/sessions/{id}/confirm
(chỉ chạy lại rule engine,              ──▶ bản nháp hồ sơ
 không gọi lại AI)
```

`/api/scan` nhận đúng một nguồn: `demo_repo`, `case`, `zip_base64` (≤20 MB) hoặc `github_url` (repo công khai, tải zip nhánh mặc định). Các endpoint khác: `GET /api/health`, `GET /api/demo-repos`, `GET /api/options`, `GET /api/sessions/{id}`, `POST /api/ask` (giống ô nhập của bản dòng lệnh).

Phiên lưu trong bộ nhớ, hết hạn sau 60 phút, tối đa 100 phiên. CORS chỉ mở cho localhost, để một trang web lạ mở trên máy không gọi được API và đốt tiền model. Hợp đồng đầy đủ, mã lỗi và ví dụ response: [docs/api.md](docs/api.md).

---

## 9. Cấu hình

Đặt trong `.env` hoặc biến môi trường. Không điền gì thì chạy chế độ giả (`MODEL_PROVIDER=fake`).

| Biến | Ý nghĩa |
|---|---|
| `MODEL_PROVIDER` | `openai` · `anthropic` · trống/`fake` |
| `MODEL_NAME` | model phân loại cột (và chế độ `llm` nếu không có model kiểm chứng) |
| `MODEL_NAME_VERIFY` | model mạnh hơn cho bước kiểm chứng đường đi. Trống thì dùng `MODEL_NAME` |
| `API_KEY` | key của nhà cung cấp |
| `MODEL_MAX_TOKENS`, `MODEL_TEMPERATURE` | tuỳ chọn |
| `LEXTRACE_MODE` | `rule` · `hybrid` (mặc định) · `llm` |
| `LEXTRACE_LLM_CODES` | `closed`: cho chế độ `llm` xem danh sách mã hợp lệ |
| `LEXTRACE_LLM_MODEL` | model riêng cho chế độ `llm` |
| `LEXTRACE_UI` | `web` để `run.py` bật server thay vì bản dòng lệnh |
| `LEXTRACE_HOST`, `LEXTRACE_PORT` | địa chỉ server, mặc định `127.0.0.1:8000` |
| `LEXTRACE_WEB_DIR` | thư mục giao diện |
| `LEXTRACE_CORS_ORIGIN` | thêm một origin được phép gọi API |
| `LEXTRACE_DEMO_DIR` | thư mục repo demo |

`ai.py` gọi API bằng `urllib`, thử lại tối đa 3 lần (chờ 2 rồi 4 giây) khi gặp 408, 409, 429 hoặc 5xx, và che API key trong mọi thông báo lỗi.

---

## 10. Cấu trúc thư mục

```
Lextrace/
├── run.py                   # một lệnh cho mọi việc: app, check, eval, score, simulate
├── codebase/
│   ├── agent.py             # answer(text): workflow 6 bước, cổng xac_nhan, chế độ llm
│   ├── tools.py             # 6 công cụ @tool + context dùng chung
│   ├── scanner.py           # tầng tĩnh: schema, sink, consent, lọc secret
│   ├── classify.py          # phân loại cột: từ khoá / LLM
│   ├── verify.py            # kiểm chứng đường đi: so tên cột / LLM, quy tắc email
│   ├── rules.py             # rule engine C1, C2, C3
│   ├── legal.py             # nạp bảng luật, cite(), normalize()
│   ├── report.py            # render output chữ + khối JSON
│   ├── ai.py                # call_model(): OpenAI / Anthropic / fake
│   ├── tracing.py           # @tool, @model_call, trace
│   ├── app.py               # bản dòng lệnh
│   ├── service.py           # lớp dịch vụ cho web (scan, analyze, business, confirm)
│   └── server.py            # HTTP server
├── data/
│   ├── legal/               # bảng luật JSON, chunks, văn bản gốc, SOURCES.md
│   ├── cases/               # 60 + 12 case có nhãn, LABELING.md, validate_cases.py
│   ├── demo_repos/          # repo_a, repo_b, repo_c
│   └── DATA_CARD.md
├── eval/                    # benchmark, metric spec, bộ chạy, chấm, ablation, run-1..4.csv, report.md
├── cost/                    # simulate.py, personas.yaml, kết quả simulate-1, cost-estimate.md
├── traces/                  # trace từng lần gọi model / công cụ của các lượt đã chạy
├── scripts/                 # crawl_legal, crawl_corpus, scan_corpus
├── docs/                    # api.md, connect-model.md, demo-kich-ban.md, screenshots/, design/ui (giao diện web)
├── web/                     # giao diện dự phòng một file
└── tests/                   # 240 test unittest
```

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
