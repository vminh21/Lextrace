# LexTrace

LexTrace đọc mã nguồn một app Next.js + Supabase và trả lời một câu hỏi: app này đã làm phát sinh nghĩa vụ bảo vệ dữ liệu cá nhân nào theo luật Việt Nam, dòng code nào gây ra, và điều luật nào làm căn cứ.

Nó kiểm ba nhóm nghĩa vụ, theo Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15 và Nghị định 356/2025/NĐ-CP:

| Nhóm | Câu hỏi | Căn cứ chính |
|---|---|---|
| **C1** | App có gửi dữ liệu cá nhân sang dịch vụ đặt ngoài Việt Nam không (OpenAI, Anthropic, Google, email, analytics…)? | Luật 91 Điều 20 |
| **C2** | App có xin và lưu được bằng chứng đồng ý không? Có ô đồng ý tích sẵn, hay câu kiểu "tiếp tục sử dụng là đồng ý" không? | Luật 91 Điều 9, NĐ 356 Điều 6 |
| **C3** | Hộ kinh doanh, doanh nghiệp nhỏ, siêu nhỏ còn được miễn nghĩa vụ không, hay đã mất miễn trừ vì xử lý dữ liệu nhạy cảm hoặc vượt 100.000 chủ thể? | Luật 91 Điều 38, NĐ 356 Điều 4, Điều 41 |

> Kết quả là gợi ý từ phân tích tĩnh để người chịu trách nhiệm xem lại. Đây không phải ý kiến pháp lý, không phải chứng nhận tuân thủ, và LexTrace không bao giờ tự nộp hồ sơ đi đâu.

Người dùng mà nhóm nhắm tới là freelancer hoặc agency dựng app cho khách SME Việt Nam (thường bằng Lovable, Bolt, Cursor, Claude Code) và cần biết trước khi bàn giao rằng app đã kích hoạt nghĩa vụ gì.

---

## Mục lục

1. [Chạy thử trong 3 phút](#1-chạy-thử-trong-3-phút)
2. [Đầu vào](#2-đầu-vào)
3. [Pipeline chính](#3-pipeline-chính)
4. [Ba chế độ chạy](#4-ba-chế-độ-chạy)
5. [Context và tool registry](#5-context-và-tool-registry)
6. [Bảng luật: registry trích dẫn đóng](#6-bảng-luật-registry-trích-dẫn-đóng)
7. [Pipeline dữ liệu](#7-pipeline-dữ-liệu)
8. [Đánh giá: case, benchmark, chấm điểm, ablation](#8-đánh-giá)
9. [Web UI và API](#9-web-ui-và-api)
10. [Cấu hình](#10-cấu-hình)
11. [Cấu trúc thư mục](#11-cấu-trúc-thư-mục)
12. [Kết quả đo được và giới hạn](#12-kết-quả-đo-được-và-giới-hạn)
13. [Nguồn gốc](#13-nguồn-gốc)

---

## 1. Chạy thử trong 3 phút

Cần Python 3.10 trở lên. Phần chính chỉ dùng thư viện chuẩn, không phải `pip install` gì. (`pypdf` trong `requirements.txt` chỉ dùng cho script crawl luật.)

```bash
git clone https://github.com/vminh21/Lextrace.git
cd Lextrace

# Bản dòng lệnh, chế độ rule: không gọi model, không cần API key
SHP_MODE=rule python3 run.py
```

Ở dấu nhắc, gõ:

```
repo:data/demo_repos/repo_c
```

Bạn sẽ thấy C2 = `KICH_HOAT_NANG` vì form đăng ký có ô đồng ý `defaultChecked` ở `components/DangKyForm.tsx:10`, và C3 = `CAN_NGUOI_XAC_NHAN` vì bảng `bookings` có cột `vi_tri_gan_nhat` (nhóm vị trí, NĐ 356 Điều 4 điểm h) nhưng hệ thống chưa biết loại hình doanh nghiệp. Gõ tiếp `xac_nhan` để sinh bản nháp hồ sơ đánh giá tác động.

Muốn có AI thật (chế độ `hybrid`, mặc định):

```bash
cp .env.example .env      # điền MODEL_PROVIDER, MODEL_NAME, API_KEY
python3 run.py
```

Muốn dùng giao diện web:

```bash
SHP_UI=web python3 run.py          # mở http://127.0.0.1:8000
```

Chạy test:

```bash
python3 -m unittest discover -s tests     # 240 test, 1 skip
```

---

## 2. Đầu vào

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

## 3. Pipeline chính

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

## 4. Ba chế độ chạy

Đặt bằng biến môi trường `SHP_MODE`.

| Chế độ | Phân loại cột | Kiểm chứng sink | Kết luận | Gửi gì ra ngoài |
|---|---|---|---|---|
| `rule` | từ khoá | so tên cột | rule engine | không gửi gì |
| `hybrid` (mặc định) | model nhỏ | model lớn | rule engine | tên cột, đoạn code đã lọc secret |
| `llm` | — | — | model tự kết luận và tự nêu mã điều luật | toàn bộ case đã lọc secret |

`llm` là cấu hình B của ablation, chỉ để đo xem một LLM đọc luật thô có trích sai mã không. Kết quả của chế độ này không đưa cho người dùng. Mã nào model nêu mà không có trong `citations.json` được giữ nguyên và liệt kê riêng ở `ma_ngoai_bang_luat`. `SHP_LLM_CODES=closed` cho model xem trước danh sách mã hợp lệ để so công bằng hơn với `hybrid`.

---

## 5. Context và tool registry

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

## 6. Bảng luật: registry trích dẫn đóng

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

## 7. Pipeline dữ liệu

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

## 8. Đánh giá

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

(`run.py check` sẽ cảnh báo thiếu `TEAMS.md`. Đó là phần kiểm còn lại từ khung hackathon, bỏ qua được.)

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

Lưu ý khi chạy trong repo này: holdout 10 câu đã được dùng một lần ở repo gốc (kết quả ở mục 12), nhưng file khoá và lịch sử git không đi theo. Script sẽ cho chạy lại, và kết quả lần đó không còn là số đo độc lập.

Chạy thử với `--limit` sinh file `eval/ablation-*-thu.*`, đã có trong `.gitignore`.

### Mô phỏng chi phí — `cost/simulate.py`

```bash
python3 run.py simulate --try       # 10 phiên
python3 run.py simulate             # theo persona trong cost/personas.yaml
```

Sinh phiên theo persona, chạy thật qua `answer()`, tính chi phí mỗi phiên, mỗi task thành công và mỗi tháng từ token đo được. Cần model thật: với model giả, token bằng 0 nên lượt chạy chỉ ghi ra `cost/simulate-mock.csv` và không được tính. Tỉ lệ thành công lấy từ lượt `eval/run-N.csv` mới nhất đã chấm (hoặc chỉ định bằng `--rate-from`), nên cần chạy `eval` và `grade` trước.

---

## 9. Web UI và API

```bash
SHP_UI=web python3 run.py       # hoặc: python3 codebase/server.py
```

Server viết bằng `http.server` của thư viện chuẩn, chỉ lắng nghe `127.0.0.1:8000`. Giao diện chính ở `docs/design/ui/` (React chạy thẳng trong trình duyệt, thư viện vendor kèm sha256). Bản dự phòng một file ở `web/`, bật bằng `SHP_WEB_DIR=web`.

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

## 10. Cấu hình

Đặt trong `.env` hoặc biến môi trường. Không điền gì thì chạy chế độ giả (`MODEL_PROVIDER=fake`).

| Biến | Ý nghĩa |
|---|---|
| `MODEL_PROVIDER` | `openai` · `anthropic` · trống/`fake` |
| `MODEL_NAME` | model phân loại cột (và chế độ `llm` nếu không có model kiểm chứng) |
| `MODEL_NAME_VERIFY` | model mạnh hơn cho bước kiểm chứng đường đi. Trống thì dùng `MODEL_NAME` |
| `API_KEY` | key của nhà cung cấp |
| `MODEL_MAX_TOKENS`, `MODEL_TEMPERATURE` | tuỳ chọn |
| `SHP_MODE` | `rule` · `hybrid` (mặc định) · `llm` |
| `SHP_LLM_CODES` | `closed`: cho chế độ `llm` xem danh sách mã hợp lệ |
| `SHP_LLM_MODEL` | model riêng cho chế độ `llm` |
| `SHP_UI` | `web` để `run.py` bật server thay vì bản dòng lệnh |
| `SHP_HOST`, `SHP_PORT` | địa chỉ server, mặc định `127.0.0.1:8000` |
| `SHP_WEB_DIR` | thư mục giao diện |
| `SHP_CORS_ORIGIN` | thêm một origin được phép gọi API |
| `SHP_DEMO_DIR` | thư mục repo demo |

`ai.py` gọi API bằng `urllib`, thử lại tối đa 3 lần (chờ 2 rồi 4 giây) khi gặp 408, 409, 429 hoặc 5xx, và che API key trong mọi thông báo lỗi. Tên biến bắt đầu bằng `SHP_` là di sản từ tên cũ "Ship Hợp Pháp" (xem mục 13).

---

## 11. Cấu trúc thư mục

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
├── eval/                    # benchmark, metric spec, grade, ablation, build_benchmark, run_eval
├── cost/                    # simulate.py, personas.yaml
├── scripts/                 # crawl_legal, crawl_corpus, scan_corpus
├── docs/                    # api.md, connect-model.md, design/ui (giao diện web)
├── web/                     # giao diện dự phòng một file
└── tests/                   # 240 test unittest
```

---

## 12. Kết quả đo được và giới hạn

Số dưới đây chép từ báo cáo đánh giá của repo gốc (lượt chạy ngày 28/11/2026, model thật, chế độ `hybrid`, 30 câu benchmark).

| Lượt | Đạt | `trich_dan_dung` | `tu_choi_dung` |
|---|---|---|---|
| 1 | 21/30 (70%) | 15/21 (71%) | 13/14 (93%) |
| 2, sau một lần sửa | 24/30 (80%) | 17/21 (81%) | 14/14 (100%) |

Hai lượt chạy lại cùng code cho 24/30 và 23/30, nên con số thật là khoảng 23–24/30. Trên holdout 10 câu: `hybrid` 8/10, `rule` 8/10, chỉ LLM 0/10.

Những gì còn yếu, nói thẳng:

- **Bỏ sót dữ liệu gửi ra nước ngoài trên code thật.** 4/5 câu loại này vẫn trượt sau lần sửa. Hệ thống chưa lần được dữ liệu đi qua nhiều file, hay nằm trong file âm thanh, ảnh. Vì vậy báo cáo luôn ghi "không thấy bằng chứng trong mã nguồn đã quét" thay vì "an toàn", và luôn liệt kê mọi lời gọi ra ngoài để người xem lại.
- **Cải thiện nằm ở câu tự viết.** Từ lượt 1 sang lượt 2, câu tự viết đi từ 15/18 lên 18/18, câu từ code thật giữ nguyên 6/12.
- **Nhãn chưa qua luật sư.** Toàn bộ nhãn do nhóm tự dán.
- **Phạm vi hẹp.** Chỉ Next.js + Supabase, chỉ ba nhóm C1, C2, C3, chỉ phân tích tĩnh. Không quét app đang chạy, không xuất `.docx`, không có tài khoản người dùng.

---

## 13. Nguồn gốc

LexTrace được tách ra từ repo hackathon của nhóm MKTT (AI20K, VinUni): [ddkhoa2605/K5-Day15-L3B-MKTT](https://github.com/ddkhoa2605/K5-Day15-L3B-MKTT). Ở đó dự án mang tên "Ship Hợp Pháp", nên trong code vẫn còn tiền tố `SHP_`, User-Agent `ship-hop-phap-crawler` và một số chú thích nhắc tới `spec.md`, task của từng thành viên. Repo này chỉ giữ phần sản phẩm: code, dữ liệu luật, case có nhãn, bộ đánh giá và test. Phần bằng chứng phỏng vấn, khảo sát, kết quả từng lượt chạy, trace, slide và reflection vẫn nằm ở repo gốc, cùng toàn bộ lịch sử commit.

Văn bản luật trong `data/legal/raw/` là văn bản công khai, lấy từ các nguồn ghi ở `SOURCES.md`. Case trong `corpus_cases.jsonl` dựng từ code repo công khai, đã ẩn danh, chỉ giữ mã `repo-NN`.
