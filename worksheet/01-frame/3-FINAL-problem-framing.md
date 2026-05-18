---
artifact: 4 — Problem Framing (bản nộp phase Frame)
bai-tap: Frame — đóng khung vấn đề thật
phase: Double Diamond vòng 1 · ◆ output (chốt — owner xác nhận)
time: ~13 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 2-quick-win.md · prompts/03-problem-framing-challenge.md
nop-cuoi: Có — đây là bản nộp của phase Frame (Part A · A3 Working Canvas mục Problem Framing)
---

# 3 — FINAL: Problem Framing

Mục tiêu: đóng khung Quick Win đã chọn cho thật cụ thể. Đây **không phải** bản đề xuất giải pháp — là tài liệu trả lời đúng 1 câu: *"nhóm đã hiểu đúng vấn đề chưa?"*. Đây là output chốt của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1, và là một mục trong A3 Working Canvas nộp cuối buổi.

Lý do làm bước này: một AI Pilot Plan cho vấn đề SAI — dù viết hay — vẫn sai. Đa số nhóm trượt Gate 3 vì khung chung chung ("học viên cần học tốt hơn", "coach quá tải") — câu đó không đo được, không ai chịu trách nhiệm, không biết khi nào thành công.

Quy tắc: **pain phải có số.** "Nhiều người phàn nàn" không phải evidence. "200 câu hỏi/tuần × 20 phút = 67 giờ/tuần" mới là evidence. Trong lab dùng số giả định cũng được, nhưng phải nói rõ số đến từ đâu.

## Trong ~13 phút này, nhóm sẽ làm 3 việc

Điền 9 mục Problem Framing. Tự phản biện: có còn câu chung chung không? Cuối cùng chốt: owner (giả định) có xác nhận đúng vấn đề không? Nếu chưa → quay lại file 1 hoặc 2, đừng sang Solution.

---

## 9 mục Problem Framing

Câu hỏi phụ (tự trả lời trước khi điền):

- Một người ngoài đọc khung này có biết CHÍNH XÁC ai đau, đau cái gì không?
- Nếu KHÔNG có baseline thì nhóm đo "tốt hơn" bằng cách nào?
- Mục Open Questions trống = nguy hiểm (chưa nghĩ đủ). Nhóm còn chưa biết gì?

### Trả lời

1. **Original Ask** (stakeholder nói gì, nguyên văn):
   AI hỗ trợ học viên làm lab/code/bài tập: gợi ý bước tiếp theo, debug, review trước khi nộp — nhưng KHÔNG làm hộ bài.

2. **Reframed problem** (vấn đề thật sau khi tách):
   Học viên track Product (~80 người) làm lab D28 (AI Pilot Plan) trong 70 phút, thường nộp bài thiếu ít nhất 1 trong 3 mục bắt buộc của rubric (chỉ số thành công, ngân sách, tiêu chí dừng) vì không có công cụ tự kiểm tra trước submit. Coach không đủ thời gian để review từng bài trước giờ nộp, dẫn đến feedback muộn và học viên không có cơ hội sửa.

3. **Current workflow** (hiện tại đang xử lý thế nào, kể cả "không ai làm gì"):
   - Học viên đọc đề lab + rubric → làm bài trong 70 phút.
   - Một số tự kiểm tra theo cảm tính, phần lớn không có công cụ hỗ trợ.
   - Nộp bài qua LMS → coach chấm sau buổi.
   - Coach phát hiện thiếu sót → viết feedback → học viên nhận sau 1–2 ngày.
   - Học viên có thể sửa ở bài sau (nếu được cho phép) nhưng đã mất momentum.

4. **Pain evidence — bằng SỐ** (ai đau · đau ở khoảnh khắc nào trong việc · tần suất · quy mô; số giả định ghi rõ nguồn giả định):

```text
- 🧮 Giả định từ 10 bài nộp D28 mẫu (track Product, nội bộ): 6/10 bài (60%) thiếu ít nhất 1 trong 3 mục bắt buộc: chỉ số thành công, ngân sách, hoặc tiêu chí dừng.
- 🧮 Giả định từ ước tính nhóm: coach mất ~15 phút/bài để ghi nhận lỗi thiếu sót và viết feedback định hướng. Nếu học viên tự bắt trước, thời gian này giảm xuống ~5 phút/bài (chỉ cần review chất lượng nội dung).
- 🧮 Giả định từ khảo sát nhanh (không chính thức): ~20% học viên không đọc kỹ rubric trước khi làm bài; họ chỉ đọc đề lab và tưởng "viết đủ ý là được".
- 🧮 Giả định từ quan sát buổi lab trước: trong 70 phút, coach chỉ có thể ngồi cạnh được ~5 nhóm (tỷ lệ 1:16), còn lại phải tự làm.
```

5. **Affected people** (ai dùng · ai quyết · ai là người review/expert):
   - Dùng: Học viên track AI Product làm lab D28.
   - Quyết: Lead coach track Product (quyết approve/dừng pilot).
   - Review output rủi ro cao: 1 coach đã dạy D28 (calibrate flag của AI với rubric thực tế).
   - Expert: Instructor đã viết rubric D28 (xác nhận flag đúng ý định ban đầu).

6. **Constraints** (từ `00-context.md`: privacy / human review / citation / budget / formative / adoption):
   - Privacy: Dùng bài nộp mẫu ẩn danh trong lab; không dùng tên thật học viên trong demo.
   - Human review: Mọi flag "thiếu mục rubric" từ AI phải có coach review trước khi đưa vào thực tế.
   - Citation: AI phải trích dẫn đúng mục rubric khi flag, không được bịa.
   - Budget nhỏ: Dùng Boost (LLM có sẵn + rubric riêng), không build model từ đầu.
   - Formative: Output chỉ là gợi ý tự kiểm tra, không dùng làm điểm chính thức.
   - Adoption: Học viên phải tự nguyện chạy review trước khi nộp; nếu không ai dùng thì gắn vào bước nộp bài như checklist.

7. **Quick Win đã chọn** (1 dòng, lấy từ file `2`):
   #1 — AI review bài nộp D28 (AI Pilot Plan) trước khi submit, flag thiếu chỉ số / ngân sách / tiêu chí dừng theo rubric D28.

8. **Open questions** (còn chưa biết gì — không được để trống):
   - Baseline chính xác là bao nhiêu % bài thiếu sót? Hiện tại nhóm chỉ có 10 bài mẫu, cần thêm 20–30 bài để xác nhận tỷ lệ.
   - Học viên có thực sự dùng công cụ tự kiểm tra không nếu không bắt buộc?
   - AI có bắt được lỗi "ngầm" (ví dụ: chỉ số thành công có ghi nhưng không SMART) hay chỉ bắt được lỗi "thiếu hoàn toàn"?
   - Nếu rubric D28 thay đổi giữa khóa, AI cần bao lâu để cập nhật?

9. **Validation** (đóng vai owner: *"đúng, đây là vấn đề đáng giải"* — Có / Chưa, vì sao):

```text
Giả định lead coach xác nhận: "Đúng, vấn đề lớn nhất khi chấm bài D28 là học viên thiếu chỉ số/ngân sách/tiêu chí dừng. Nếu họ tự bắt được trước, chất lượng bài nộp tăng đáng kể và tôi tiết kiệm được ít nhất 50% thời gian feedback cơ bản."
→ Validation: Có (giả định).
```

---

## Tự phản biện

- Khung này còn câu chung chung kiểu "học viên cần học tốt hơn" không?
  → Không. Khung chỉ rõ: "học viên track Product làm lab D28, nộp bài thiếu chỉ số/ngân sách/tiêu chí dừng vì không tự kiểm tra được".
- 3 câu sẽ bị hỏi: *số/giả định lấy ở đâu · giả định chính sai thì sao · tình huống nào khiến dừng.* Trả lời thử 1 câu.
  → Số/giả định từ 10 bài mẫu nội bộ + ước tính nhóm. Nếu giả định chính sai (ví dụ: bài nộp không thiếu sót nhiều như tưởng), pilot sẽ dừng ở Phase 1 vì không giải quyết pain thực sự.

---

## Trước khi sang `02-solution/`

Tự hỏi những câu sau — không cần đánh dấu ô:

- Chỉ rõ 1 nhóm người + 1 khoảnh khắc cụ thể (không "user nói chung")?
- Pain có số (hoặc kế hoạch lấy số), nói rõ số từ đâu?
- Có baseline (hoặc cách đo baseline) + ≥1 chỉ số có ngưỡng?
- Mục 9: owner (giả định) xác nhận đúng vấn đề = qua cổng phase Frame?

⚑ Coach kiểm tra ở Mốc 2: *"Ai đau? Baseline là gì? Không có baseline thì đo thế nào?"*

Owner chưa xác nhận → quay lại file `1`/`2`, đừng sang Solution. Owner xác nhận → mở `../02-solution/1-find-existing-solutions.md`.

*Liên quan: handbook §A4 · `prompts/03-problem-framing-challenge.md`*
