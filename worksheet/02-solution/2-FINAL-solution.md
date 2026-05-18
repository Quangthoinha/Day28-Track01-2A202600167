---
artifact: 5 — Solution Approach + 6 — Demo/Mockup/Flow (bản nộp phase Solution)
bai-tap: Solution — chốt cách làm + cho stakeholder nhìn thấy
phase: Double Diamond vòng 2 · ◆ siết (chốt 1 cách làm + 1 artifact trực quan)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-find-existing-solutions.md · 00-context.md · templates/demo-examples.md · prompts/05-demo-challenge.md
nop-cuoi: Có — bản nộp của phase Solution (Part B + C · A3 mục Solution Approach + Demo/Mockup/Flow)
---

# 2 — FINAL: Solution Approach + Demo/Mockup/Flow

Mục tiêu: chốt cách làm cho Quick Win (Build / Buy / Boost / Partner), nói rõ data & ai review cần có, và tạo 1 bản vẽ trực quan để stakeholder *nhìn* được. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 và là bản nộp của phase Solution.

Lý do làm bước này: hai cái bẫy. Một, "tự build" cho oai — trong khi 80–90% nhu cầu nội bộ chỉ cần Boost/Buy; tự build là quyết định khó rút lại nhất. Hai, chỉ nói bằng chữ — stakeholder không duyệt một đoạn văn, họ duyệt khi *nhìn thấy* flow. Không có bản vẽ → trượt Gate 4 dù lập luận tốt.

Quy tắc: **bản vẽ trực quan là bắt buộc; demo chạy được chỉ là điểm cộng.** *Demo đơn giản + lập luận chặt > demo đẹp + lập luận yếu.*

## Trong ~12 phút này, nhóm sẽ làm 3 việc

Chốt Build/Buy/Boost/Partner bằng decision tree + ego check. Sau đó liệt kê data cần có và ai review output rủi ro cao. Cuối cùng vẽ 1 artifact trực quan — mockup, flow, prompt flow, agent flow, hoặc cặp input-output thật. Vẽ tay / ASCII / bảng đều được.

---

## Phần A — Chốt cách làm

Đi decision tree, đừng chọn theo cảm giác:

```text
Bài này có phải LỢI THẾ CẠNH TRANH CỐT LÕI không?
 ├─ CÓ  → đội có AI engineer mạnh? CÓ → Build · KHÔNG → Boost
 └─ KHÔNG (chỉ là productivity layer) → có tool sẵn?
          CÓ → Buy · KHÔNG → Boost (model sẵn + data riêng)
```

Câu hỏi phụ:

- Nhóm chọn cách này vì *cần* hay vì *thích tự build*? Một câu thành thật.
- Hướng nào ở file `1` (đã tìm được người làm rồi) khớp với cách này — "đi từ 5 lên"?

### Trả lời

- **Cách làm chốt**: Boost
- **Lý do CẦN (không phải thích), 2–3 câu**:
  Đây không phải lợi thế cạnh tranh cốt lõi của AI20k — chỉ là lớp productivity hỗ trợ học viên nộp bài đúng chuẩn. Nhóm không có AI engineer chuyên sâu để Build model riêng trong 3 tuần. Boost cho phép dùng LLM sẵn có (GPT-4o / Claude) + rubric D28 đã có sẵn + vài bài mẫu few-shot, vừa đủ nhanh và vừa đủ chính xác cho pilot nhỏ.
- **Vì sao KHÔNG "Build từ số 0"**:
  Tự train NLP model riêng cần ít nhất vài trăm bài nộp labeled và vài tuần tuning. Nhóm không có đủ data và thời gian. Đây là bài "kiểm tra checklist" — không cần model custom.
- **Tool / API / vendor cần + ước tính chi phí thô** (budget nhỏ, ưu tiên sẵn có):
  - API: OpenAI GPT-4o hoặc Anthropic Claude 3.5 Sonnet (~$20–50/tháng cho pilot với 30 học viên × 3 lần review/bài).
  - Công cụ triển khai: Python script hoặc Google Colab (miễn phí) để chạy prompt.
  - Không cần mua EssayGrader.ai vì rubric D28 đặc thù và cần citation tiếng Việt.

## Phần B — Data & ai review (cách làm này cần gì để chạy được)

| Cần gì | Có sẵn trong AI20k? | Trong lab dùng (mẫu/giả định) | Privacy? |
|---|---|---|---|
| Data: Rubric D28 (các mục bắt buộc: chỉ số, ngân sách, tiêu chí dừng…) | Có — từ giảng viên | Dùng rubric gốc | Không nhạy cảm |
| Data: 5–10 bài nộp mẫu đã được coach chấm | Có — từ bài nộp các nhóm trước | Dùng bài mẫu ẩn danh (xóa tên, mã nhóm) | Cần ẩn danh hóa trước khi đưa vào prompt |
| Data: Template cấu trúc bài nộp D28 | Có — trong handbook | Dùng template gốc | Không nhạy cảm |

- **Output nào rủi ro cao** (sai gây hậu quả):
  Flag "thiếu chỉ số thành công" khi thực ra bài có viết nhưng AI không nhận diện được (false positive). Học viên có thể panic và thêm chỉ số thừa, hoặc bỏ qua flag và không tin tưởng tool.
- **Ai review + bao nhiêu mẫu + pass/fail theo gì**:
  - Reviewer: 1 coach đã chấm bài D28 trước đó.
  - Số mẫu: 10 bài nộp đầu tiên chạy qua AI.
  - Pass/fail: Coach xác nhận ≥80% flag là chính xác (đúng mục rubric thật thiếu). Nếu dưới 80% → tinh chỉnh prompt.
- **Có cần citation / nói "không biết" khi thiếu nguồn không**:
  Có. Mỗi flag phải trích dẫn đúng mục rubric (ví dụ: "Rubric §8 — Tiêu chí dừng: chưa ghi ≥2 mức"). Nếu AI không chắc mục nào bị thiếu, phải nói "Không xác định được — cần coach xem lại."

## Phần C — Bản vẽ trực quan (bắt buộc)

Chọn **1** dạng nhẹ nhất đủ rõ (xem `templates/demo-examples.md`): mockup 2–3 màn hình · user flow trước/sau · prompt flow · agent flow · 1 cặp input–output thật. Vẽ tay / ASCII / bảng đều được.

```text
BẢN VẼ: PROMPT FLOW — AI Review Pre-Submit D28

[Input: Bài nộp học viên (markdown)]
         ↓
[Prompt: "Bạn là reviewer theo rubric D28. Rubric có 3 mục bắt buộc:
          1. Chỉ số thành công (SMART + baseline + ngưỡng)
          2. Ngân sách (tách hạng mục)
          3. Tiêu chí dừng (≥2 mức + ai dừng)
          Kiểm tra bài nộp sau và chỉ ra mục nào THIẾU HOÀN TOÀN.
          Mỗi flag phải trích dẫn đúng mục rubric.
          Nếu không chắc, nói 'Không xác định được'.
          "
         ↓
[Output: Danh sách flag + citation mục rubric]
         ↓
[Học viên đọc flag → tự sửa bài]
         ↓
[Nộp lại bài (nếu muốn)]
         ↓
[Nếu flag rủi ro cao → Coach review trước khi coi là chính xác]
```

Cặp INPUT–OUTPUT thật (minh họa):

```text
INPUT (đoạn trích bài nộp D28):
"...
6. Ngân sách: chúng em dự kiến dùng GPT-4.
7. Thời gian: 3 tuần.
8. Tiêu chí dừng: nếu không hiệu quả thì dừng.
..."

OUTPUT (AI flag):
- 🚩 "Thiếu ngân sách chi tiết theo hạng mục" — Rubric §6 yêu cầu tách API/tool, thời gian người, hạng mục ẩn. Hiện tại chỉ ghi "dùng GPT-4" chưa đủ.
- 🚩 "Tiêu chí dừng chưa đạt" — Rubric §8 yêu cầu ≥2 mức (Cảnh báo + Nghiêm trọng) và ghi rõ ai có quyền dừng. Hiện tại chỉ có 1 mức chung chung.
- ✅ Chỉ số thành công: chưa thấy đề cập → có thể thiếu, nhưng cần xem toàn bài để xác nhận.
```

Chỗ con người review (output rủi ro cao) nằm ở:
- Sau khi AI output flag: coach xem lại 10 bài đầu để đánh giá false positive rate.
- Nếu AI nói "Không xác định được": buộc phải có coach xem tay.

Câu hỏi phụ — một người đóng vai stakeholder nhìn 20 giây: *hiểu user làm gì, nhận lại gì, không cần giải thích thêm không? Có chỗ nào "đẹp nhưng rỗng" không?*

> Stakeholder nhìn vào prompt flow sẽ thấy: học viên paste bài nộp → AI trả về flag cụ thể → học viên tự sửa. Đơn giản, không cần giải thích thêm. Không có chỗ "rỗng" vì output gắn trực tiếp vào rubric đã có.

---

## Trước khi sang `../03-pilot-plan/`

Tự hỏi những câu sau — không cần đánh dấu ô:

- Cách làm có lý do CẦN, không phải "mặc định tự build"?
- Nói rõ data cần + ai review output rủi ro cao?
- Có ≥1 bản vẽ trực quan, người ngoài hiểu trong ~20 giây?
- Có đánh dấu chỗ con người review?

⚑ Coach kiểm tra ở Mốc 3: *"Stakeholder nhìn vào đâu để hiểu flow? Mockup/sketch/demo đâu?"* Chỉ nói bằng chữ = chưa qua.

Sau bước này, mở `../03-pilot-plan/1-pilot-plan.md`.

*Liên quan: handbook §A5+§A6 · `templates/demo-examples.md` · `prompts/05-demo-challenge.md`*
