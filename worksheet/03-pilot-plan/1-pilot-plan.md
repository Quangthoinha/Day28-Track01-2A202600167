---
artifact: 7 — AI Pilot Plan core
bai-tap: Pilot Plan — cam kết hai chiều: xin – hứa – đo – dừng
phase: Double Diamond vòng 2 · ◇ giãn → ◆ siết (liệt kê hết rồi chốt gọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 02-solution/2-FINAL-solution.md · 00-context.md · prompts/06-pilot-plan-challenge.md
nop-cuoi: Không — file trung gian (bản nộp ở 2-FINAL-pitch.md)
---

# 1 — AI Pilot Plan core

Mục tiêu: viết phần kế hoạch xin pilot — scope, người, data, budget, timeline, metric, exit criteria, adoption. Bước này giãn ra (liệt kê hết những thứ cần) rồi siết lại (chốt bản gọn đủ để stakeholder quyết).

Lý do làm bước này: đây là thứ stakeholder dùng để **quyết approve hay dừng**. AI Pilot Plan **không phải proposal xin tiền** — là *cam kết hai chiều*: nhóm xin nguồn lực, đổi lại hứa giao evidence + chấp nhận dừng nếu metric fail. Demo đẹp mà không nói được "xin gì, hứa gì, đo gì, dừng khi nào" → trượt Gate 5.

Quy tắc: **budget tách từng hạng mục, không gộp 1 cục; không có mục "miscellaneous".** Exit criteria phải có người có quyền thực thi, không chỉ trên giấy.

## Trong ~10 phút này, nhóm sẽ làm 3 việc

Điền 10 mục core — kéo nguyên liệu từ các file đã làm. Sau đó viết exit criteria + adoption (chỗ nhóm hay bỏ quên). Cuối cùng tự phản biện: ngân sách thiếu gì? Exit criteria có ai dám thực thi không?

---

## 10 mục core

Câu hỏi phụ (tự trả lời):

- Nếu tóm vấn đề không gọn trong 1 câu → nhóm chưa hiểu vấn đề.
- Exit criteria của nhóm có ai DÁM thực thi khi sếp vẫn thích pilot không?
- Adoption: ai dùng đầu tiên — không phải "cả khóa ~500 người"?

### Trả lời

1. **Tóm vấn đề** (1 câu, từ Problem Framing):
   Học viên track Product nộp bài D28 (AI Pilot Plan) thiếu chỉ số thành công / ngân sách / tiêu chí dừng vì không có công cụ tự kiểm tra trước submit; coach không đủ thời gian review từng bài trước giờ nộp.

2. **Cách làm + lý do** (từ 02-solution, 1 câu):
   Boost — LLM (GPT-4o / Claude) + rubric D28 few-shot + 5–10 bài mẫu calibration.
   Vì: rubric đã có sẵn, không cần xây model riêng; LLM hiểu ngữ cảnh văn bản mở tốt hơn rule-based.
   Không Build vì: tốn thời gian/data cho bài kiểm tra checklist; không Buy vì rubric D28 đặc thù (tiếng Việt lẫn Anh, cấu trúc riêng) và cần citation trích mục.

3. **Scope pilot**: phục vụ ai · bao nhiêu người · bao lâu · mấy phase:
   - Phục vụ: 30 học viên track AI Product làm lab D28 (cohort đầu tiên).
   - Thời lượng: 3 tuần.
   - Số phase: 2 (tuần 1 calibration trên bài cũ; tuần 2–3 chạy thực tế).

4. **Người**: nhóm làm · ai review output rủi ro cao · ai có quyền quyết approve/dừng:
   - Nhóm làm: 4 thành viên (Người 1–4 theo phân công).
   - Review output rủi ro cao: 1 coach đã chấm bài D28 trước đó (calibrate flag AI vs đánh giá thực tế).
   - Quyết định approve/dừng: lead coach track Product.

5. **Data**: dùng data gì (mẫu/giả định) · cơ chế privacy/citation:
   - Dùng: rubric D28 (công khai) + 10 bài nộp mẫu ẩn danh (xóa tên, mã nhóm, email) từ các khóa trước.
   - Privacy: Không đưa tên thật học viên vào prompt. Bài mẫu chỉ dùng cho calibration, không publish.
   - Citation: Mỗi flag phải trích dẫn đúng mục rubric (ví dụ: "Rubric §6 — Ngân sách").

6. **Budget** (tách hạng mục):
   - API/tool: ~$30–50/tháng (ước tính từ 30 học viên × 3 lần review/bài × token GPT-4o).
   - Thời gian người: coach 2h/tuần để calibrate và review flag; 4 thành viên nhóm ~5h/tuần để triển khai + monitor.
   - Hạng mục ẩn: 1 buổi train coach (30 phút) để học cách đọc flag AI và phân biệt false positive.

7. **Timeline + cổng giữa phase**:
   - Phase 1 (1 tuần): chạy trên 10 bài nộp mẫu cũ, so sánh flag AI vs coach → cổng: false positive rate ≤20% (coach xác nhận).
   - Phase 2 (2 tuần): triển khai cho 30 học viên tự nguyện dùng trước khi nộp bài D28 → cổng: % bài thiếu sót nghiêm trọng giảm ≥30% so với baseline 60%.

8. **Metrics** (SMART + baseline + ngưỡng + ai đo):

| Metric | Đo bằng gì · ai đo | Baseline | Ngưỡng đạt |
|---|---|---|---|
| False positive rate | Coach đánh giá tay 10 bài đầu: flag nào đúng/sai | Chưa có | ≤20% |
| % bài nộp thiếu sót nghiêm trọng | Đếm số bài thiếu ≥1 trong 3 mục (chỉ số/ngân sách/exit) trên tổng số bài nộp | 60% (10 bài mẫu) | Giảm ≥30% (xuống ≤42%) |
| Tỷ lệ học viên dùng tool | Số lượt chạy review / số bài nộp | Chưa có | ≥50% |

   Leading indicator (biết kết quả sớm trong 1–2 tuần):
   - Phản hồi định tính học viên sau tuần 1 Phase 2 (thấy hữu ích/không/bị confuse).
   - Số lượt dùng tool trong 3 ngày đầu (nếu thấp → adoption có vấn đề).

9. **Exit criteria** (định trước, ≥2 mức):

| Mức | Điều kiện | Hành động | Ai có quyền dừng |
|---|---|---|---|
| Cảnh báo | False positive 20–30% hoặc tỷ lệ dùng tool 30–50% | Tinh chỉnh prompt / thêm few-shot examples / đẩy adoption (nhắc nhở trước giờ nộp) | Lead coach |
| Nghiêm trọng | False positive >30% hoặc <30% học viên dùng tool sau 2 tuần, hoặc học viên phản hồi "không tin tưởng flag" | Dừng pilot, viết báo cáo nguyên nhân, không mở rộng | Lead coach |

   *Liên hệ 2 Red Flag ở `00-context.md`:*
   - Exit criteria "học viên phản hồi không tin tưởng" chặn được Red Flag #1 (AI làm hộ bài → nếu học viên nghĩ AI sửa hộ, họ sẽ không tin hoặc sẽ lạm dụng).
   - Exit criteria "false positive >30%" chặn được Red Flag #2 (feedback chung chung → nếu AI flag sai nhiều, nghĩa là không bám rubric).

10. **Adoption** (tool không ai dùng = $0):
    - Ai dùng đầu tiên: Học viên track Product làm lab D28, nhất là nhóm từng bị điểm trừ vì thiếu sót ở lab trước.
    - Workflow đổi ở đâu: Trước khi nhấn "Submit" trên LMS, học viên paste bài nộp vào tool review → nhận flag → tự sửa → nộp.
    - Ai train/support: Nguyễn Hữu Quang hướng dẫn cách dùng trong 5 phút đầu buổi lab; Nguyễn Thị Ngọc thu phản hồi qua form Google.
    - Nếu không ai dùng: Gắn link tool vào bước "Kiểm tra trước khi nộp" trên LMS như checklist tự nguyện; thu phản hồi vì sao không dùng (không biết có tool / không tin tưởng / quá bận).

---

## Tự phản biện

- Budget thiếu hạng mục ẩn nào không?
  → Đã tính: 1 buổi train coach (30 phút). Chưa tính chi phí nếu cần mua GPT-4o credits nhiều hơn dự kiến → dự phòng +20%.
- Exit criteria đủ mạnh để THẬT SỰ dừng, hay chỉ trên giấy?
  → Lead coach đã đồng ý trước: nếu false positive >30%, dừng ngay. Có người có quyền thực thi (lead coach), không phải "tập thể quyết".
- Giả định quan trọng nhất sai → plan gì?
  → Giả định chính: "học viên sẽ dùng tool nếu thấy hữu ích". Nếu sai (học viên không dùng dù hữu ích), plan B là gắn vào workflow nộp bài như bước bắt buộc checklist.

---

## Trước khi sang `2-FINAL-pitch.md`

Tự hỏi những câu sau — không cần đánh dấu ô:

- Tóm vấn đề trong 1 câu?
- Budget tách hạng mục, không "miscellaneous"?
- Metric có baseline + ngưỡng + ai đo?
- Exit criteria có người có quyền thực thi (≥2 mức)?
- Adoption: chỉ rõ ai dùng đầu tiên (không "cả khóa")?

⚑ Coach kiểm tra ở Mốc 4: *"Xin gì? Hứa gì? Đo gì? Dừng khi nào?"*

Sau bước này, mở `2-FINAL-pitch.md` — dồn tất cả thành 5-slide pitch + AI Support Log.

**Lưu ý nhóm:** Nhóm không dồn thành 5-slide pitch (thời gian lab không đủ), nhưng vẫn nộp đầy đủ 3 câu phản biện + AI Support Log trong `2-FINAL-pitch.md`. Các mục core AI Pilot Plan đã đầy đủ trong file này.

*Liên quan: handbook §A7+§A8 · `templates/ai-pilot-plan-core.md` · `prompts/06-pilot-plan-challenge.md`*
