---
artifact: 3 — Quick Win Selection
bai-tap: Frame — chọn lát cắt làm trước
phase: Double Diamond vòng 1 · ◆ siết (hội tụ về 1 lựa chọn)
time: ~10 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-intake-breakdown.md · prompts/02-quick-win-challenge.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 2 — Quick Win: chọn lát cắt làm trước

Mục tiêu: từ 5–8 use case ở file `1`, chấm điểm nhanh và chốt **1 Quick Win** để pilot đầu tiên — kèm lý do chọn và lý do *không* chọn các phần khác. Đây là nửa "siết lại" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1.

Lý do làm bước này: đây là quyết định quan trọng nhất của phase Frame. Quick Win **không phải** phần dễ nhất hay nghe hay nhất — là phần *chứng minh được giá trị nhanh và có người ủng hộ*. Chọn sai → pilot fail → mất uy tín → khó xin pilot tiếp. Nhóm phải chọn được *và bảo vệ được bằng lý do*, không bằng cảm tính.

Quy tắc: **điểm số chỉ là gợi ý, không phải đáp án.** Đừng để con số quyết thay nhóm — nó chỉ giúp so sánh.

## Bước 0 — Lấy 4–6 use case mạnh nhất từ file `1` (1 phút)

Use case được đưa vào chấm: #1, #2, #3, #4, #5 (5 use case độc lập). #6 và #8 bị loại vì phụ thuộc vào use case khác.

## Trong ~10 phút này, nhóm sẽ làm 3 việc

Chọn 4–6 ứng viên từ file trước. Chấm điểm 4 trục cho từng use case — nhưng nhớ điểm chỉ là gợi ý. Sau đó viết 1 lý do nên và 1 lý do không cho top 2. Cuối cùng chốt Quick Win + ai ủng hộ + cái không chọn.

---

## Phần A — Chấm điểm 4 trục (1–5 mỗi trục)

Câu hỏi phụ (tự trả lời):

- "Risk" ở đây là *sai thì mất gì* — chọn đúng việc chính của user (task centrality) thì sai cũng đỡ đau; chọn việc lớn nhất thì sai rất đắt. Use case nào risk thấp thật?
- Use case nào có sẵn data + có người trong AI20k thật sự muốn dùng?

| Use case | Impact | Feasibility | Evidence nhanh | Risk (cao = an toàn) | Tổng |
|---|:--:|:--:|:--:|:--:|:--:|
| #1 Review bài nộp D28 trước khi submit | 5 | 5 | 5 | 4 | 4.80 |
| #2 Hint bot khi kẹt bước lab | 4 | 4 | 4 | 3 | 3.75 |
| #3 Code/debug assistant cho lab kỹ thuật | 4 | 3 | 3 | 3 | 3.30 |
| #4 Kiểm tra bài nộp thiếu field nào | 4 | 5 | 5 | 4 | 4.60 |
| #5 Giải thích đề lab 3 mức độ | 3 | 4 | 4 | 3 | 3.50 |

(Thang điểm chi tiết: `templates/quick-win-scoring.md`.)

> Tính tổng theo công thức: Impact×0.30 + Feasibility×0.25 + Evidence×0.25 + Risk×0.20
> - #1: 5×0.30 + 5×0.25 + 5×0.25 + 4×0.20 = 1.50 + 1.25 + 1.25 + 0.80 = 4.80
> - #2: 4×0.30 + 4×0.25 + 4×0.25 + 3×0.20 = 1.20 + 1.00 + 1.00 + 0.60 = 3.75
> - #3: 4×0.30 + 3×0.25 + 3×0.25 + 3×0.20 = 1.20 + 0.75 + 0.75 + 0.60 = 3.30
> - #4: 4×0.30 + 5×0.25 + 5×0.25 + 4×0.20 = 1.20 + 1.25 + 1.25 + 0.80 = 4.60
> - #5: 3×0.30 + 4×0.25 + 4×0.25 + 3×0.20 = 0.90 + 1.00 + 1.00 + 0.60 = 3.50

## Phần B — 1 lý do nên / 1 lý do không, cho top 2

**Ứng viên A — #1 Review bài nộp D28 trước khi submit**

```text
Nên chọn vì:
- Data sẵn có: rubric D28 đã có, bài nộp mẫu có sẵn, không cần xây dựng data mới.
- Impact rõ: giảm số bài nộp bị thiếu sót nghiêm trọng (chỉ số, ngân sách, tiêu chí dừng) — đây là lỗi phổ biến nhất khi chấm.
- Evidence nhanh: có thể chạy trên 10 bài nộp mẫu trong 1 tuần, so sánh số lỗi trước/sau khi dùng AI.
- Risk thấp: AI chỉ "flag" chứ không sửa bài thay học viên; output rủi ro cao vẫn cần coach review nếu học viên muốn chắc chắn.

Không nên vì:
- Nếu học viên tin tưởng AI quá mức và không tự kiểm tra lại, có thể bỏ sót lỗi AI không bắt được.
- Cần calibrate rubric D28 để AI không flag nhầm những mục hợp lệ.
```

**Ứng viên B — #4 Kiểm tra bài nộp thiếu field nào**

```text
Nên chọn vì:
- Rất dễ triển khai: chỉ cần so khớp cấu trúc bài nộp với template/rubric (thiếu section nào, thiếu mockup, thiếu exit criteria).
- Evidence nhanh: chạy trên 10 bài cũ là thấy ngay số field còn thiếu.

Không nên vì:
- Chỉ kiểm tra "có/không" chứ không đánh giá chất lượng nội dung. Học viên có thể viết đủ field nhưng nội dung yếu.
- Impact thấp hơn #1 vì chỉ giải quyết "thiếu" chứ không giải quyết "sai".
```

## Phần C — Chốt Quick Win

- **Quick Win nhóm chọn**: #1 — AI review bài nộp D28 (AI Pilot Plan) trước khi submit, flag thiếu chỉ số / ngân sách / tiêu chí dừng theo rubric D28.
- **Vì sao chọn cái này trước** (2–4 câu, bám điểm + impact + evidence nhanh):
  Điểm cao nhất ở cả 4 trục, đặc biệt Feasibility và Evidence nhanh (rubric đã có, bài mẫu có sẵn). Impact trực tiếp đến cả học viên (giảm bị điểm trừ) và coach (giảm thời gian reject bài thiếu sót). Risk thấp vì AI chỉ flag, không tự sửa bài. Nếu thành công, mở rộng sang #4 (kiểm tra field) và #7 (tiền kiểm rubric toàn diện) tự nhiên.
- **Ai trong AI20k sẽ ủng hộ pilot này** (và vì sao họ care — "có người ủng hộ" thường quan trọng hơn "impact cao"):
  Lead coach track Product, vì họ phải reject liên tục các bài thiếu chỉ số/ngân sách. Học viên cũng ủng hộ vì được "bắt lỗi" trước khi nộp, giảm stress.
- **Nhóm KHÔNG chọn gì + vì sao** (≥2 use case bị loại):
  1. **#3 Code/debug assistant**: Feasibility thấp (cần cấu hình môi trường code riêng, phụ thuộc ngôn ngữ lab), Evidence chậm (phải đợi học viên viết code mới đo được), Risk trung bình (dễ vượt ranh giới "gợi ý" sang "sửa hộ").
  2. **#5 Giải thích đề lab 3 mức độ**: Impact thấp hơn vì học viên D28 đã có handbook và slide; việc đau nhất không phải "không hiểu đề" mà là "làm sai/thiếu bài". Ngoài ra cần nhiều thời gian viết lại đề theo 3 level hơn là dùng rubric có sẵn.

---

## Phát hiện ban đầu

- #1 và #4 có thể chạy song song nhưng #1 giải quyết cả "thiếu" lẫn "sai" (dựa trên rubric), trong khi #4 chỉ giải quyết "thiếu". Vì vậy #1 là lựa chọn mạnh hơn.
- #2 (hint bot) rất hay nhưng khó đo evidence nhanh (phải đợi học viên thực sự bị kẹt). Nên để phase 2.
- Cần đảm bảo AI Support Log ghi lại mỗi lần review để tránh Red Flag "không biết AI đã can thiệp gì".

## Câu hỏi mở (mang sang Problem Framing)

- Baseline hiện tại: bao nhiêu % bài nộp D28 bị thiếu sót nghiêm trọng theo rubric? (Cần hỏi coach hoặc đếm từ bài cũ.)
- Nếu học viên nhận flag "thiếu chỉ số" nhưng không biết chỉ số nào là đủ tốt, họ có thêm được không?
- Làm sao đảm bảo AI không bịa ra rubric (cần citation từ tài liệu khóa) — liên quan Red Flag #2 (feedback chung chung).

---

## Trước khi sang `3-FINAL-problem-framing.md`

Tự hỏi những câu sau — không cần đánh dấu ô:

- Có bảng chấm 4 trục cho ≥4 use case?
- Chốt 1 Quick Win, lý do bám số/impact (không "nghe hay")?
- Nêu rõ ai ủng hộ pilot này?
- Ghi rõ ≥2 phần KHÔNG chọn + lý do?

⚑ Đây là phần coach kiểm tra ở Mốc 1: *"Vì sao không làm full tool? Vì sao chọn lát cắt này trước?"*

Sau bước này, mở `3-FINAL-problem-framing.md` — đóng khung vấn đề thật (bản nộp của phase Frame).

*Liên quan: handbook §A3 · `templates/quick-win-scoring.md` · `prompts/02-quick-win-challenge.md`*
