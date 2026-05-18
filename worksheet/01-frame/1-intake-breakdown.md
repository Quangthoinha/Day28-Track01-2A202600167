---
artifact: 1 — Track & Big Ask + 2 — Tool Breakdown
bai-tap: Frame — nghe đúng đề rồi tách nhỏ
phase: Double Diamond vòng 1 · ◇ giãn (nghe rộng, chưa chốt)
time: ~12 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 00-context.md · track card · prompts/01-breakdown.md
nop-cuoi: Không — file trung gian (bản chốt phase này ở 3-FINAL-problem-framing.md)
---

# 1 — Intake & Breakdown: nghe đúng đề, tách nhỏ

Mục tiêu: cả nhóm hiểu giống nhau "công cụ lớn stakeholder muốn", rồi tách nó thành 5–8 use case nhỏ làm được riêng. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 1 — nghe rộng, tách rộng, chưa chọn.

Lý do làm bước này: hai cái bẫy chết người ở đây. Một, nhận đề literal ("làm con chatbot") rồi nhảy vào build — trong khi yêu cầu mơ hồ thường chỉ là triệu chứng. Hai, ôm cả công cụ lớn đi pitch "build cả platform" → trượt Gate 1 ngay. Tách nhỏ là động tác bắt buộc để từ "một ý tưởng to" sang "danh sách phần làm được".

Quy tắc: **nghe trước, tách trước, chưa chọn.** Bước này không được chốt Quick Win (việc đó ở file `2`).

## Bước 0 — Đọc track card + 00-context (2 phút)

Đọc track card được giao và `00-context.md` (mục 2 đã điền). Đừng lướt.

## Trong ~12 phút này, nhóm sẽ làm 3 việc

Đầu tiên, đọc track card và context để cả nhóm cùng ngôn ngữ. Sau đó, phát biểu lại Big Ask bằng lời mình — nếu 3 người nói 3 kiểu thì chưa hiểu giống nhau. Cuối cùng, tách công cụ lớn ra thành từng miếng nhỏ: 5–8 use case độc lập, viết dạng "AI làm X cho ai để Y".

---

## Phần A — Phát biểu lại Big Ask bằng lời nhóm

Đừng chép lại đề. Cả nhóm nói lại "công cụ lớn stakeholder muốn" bằng lời mình. Nếu 3 người nói 3 kiểu khác nhau → chưa hiểu giống nhau, bàn thêm.

Câu hỏi phụ (tự trả lời):

- Stakeholder nói họ muốn gì, và họ thực sự *cần* gì — có khác nhau không?
- "Tại sao bây giờ?" — ở quy mô ~500 người, cái gì đang đau khiến phải làm công cụ này lúc này?
- Ai là người dùng đầu tiên thật sự, không phải "cả khóa"?

### Trả lời

- **Big Ask, viết lại bằng lời nhóm (2–3 câu)**:
  Stakeholder muốn một AI assistant đồng hành cùng học viên trong quá trình làm lab: giúp họ tự kiểm tra bài nộp trước khi submit, gợi ý bước tiếp theo khi bị kẹt, và debug code — nhưng **không được làm hộ bài**. Cái họ thực sự cần là giảm tải cho coach (không thể ngồi cạnh từng nhóm) và giảm số bài nộp bị thiếu sót nghiêm trọng sau khi đã hết giờ lab.
- **Tại sao bây giờ**:
  Lab D28 chỉ có ~70 phút, học viên hay kẹt ở framing (không biết bắt đầu từ đâu), thiếu trường trong bài nộp (quên chỉ số/ngân sách/tiêu chí dừng), hoặc bug code không có người hỗ trợ ngay. Coach ~10 người cho ~80 học viên track Product = tỷ lệ 1:8, không đủ ngồi kèm liên tục.
- **Người dùng đầu tiên cụ thể**:
  Học viên track AI Product đang làm lab D28 (AI Pilot Plan), nhất là nhóm có thành viên ít kinh nghiệm viết plan hoặc chưa quen với rubric chấm điểm.

## Phần B — Tách công cụ lớn thành 5–8 use case

Nhìn mục **Big Vision Modules** trong track card. Mỗi dòng = 1 use case làm được riêng, viết dạng *"AI làm X cho ai để họ Y"* — không phải tính năng mơ hồ. Cần 5–8 dòng (ít hơn 5 = chưa tách đủ; nhiều hơn 8 = đang liệt kê vụn).

| # | Use case (AI làm gì · cho ai · để họ làm được gì) | Người dùng | Làm được độc lập? |
|---|---|---|---|
| 1 | AI review bài nộp D28 trước khi submit — flag thiếu chỉ số/ngân sách/tiêu chí dừng theo rubric | Học viên | Có |
| 2 | AI hint bot: khi học viên kẹt ở 1 bước lab, hỏi câu gợi mở thay vì đưa đáp án | Học viên | Có |
| 3 | AI trợ lý code/debug cho lab kỹ thuật (Python / API call / prompt engineering) | Học viên | Có |
| 4 | AI kiểm tra bài nộp thiếu field nào (thiếu section, thiếu mockup, thiếu exit criteria) | Học viên | Có |
| 5 | AI giải thích đề lab bằng lời dễ hiểu theo 3 mức độ (cơ bản / áp dụng / nâng cao) | Học viên | Có |
| 6 | AI báo coach nhóm nào kẹt quá lâu ở 1 bước (dựa trên thời gian không có tiến triển) | Coach | Không — phụ thuộc #2 |
| 7 | AI tiền kiểm rubric trước khi nộp: so bài nộp với rubric D28, đánh dấu ô chưa đạt | Học viên | Có (nhưng chồng chéo #1) |
| 8 | AI Support Log tự động ghi lại mỗi lần AI đã can thiệp để coach audit | Coach + admin | Không — phụ thuộc #1-#5 |

Cần ít nhất **4 use case thật sự độc lập** (làm được mà không cần cái khác xong trước). Nếu nhiều cái phụ thuộc nhau → gộp hoặc viết lại cho tách bạch.

> Nhóm đã có 5 use case độc lập: #1 (pre-submit review), #2 (hint bot), #3 (code/debug), #4 (missing-field check), #5 (đề giải thích 3 level). Các use case còn lại phụ thuộc hoặc là layer monitoring.

---

## Phát hiện ban đầu

- Track 3 có Red Flag "AI làm hộ bài". Do đó use case #2 (hint bot) và #3 (debug) phải thiết kế rõ ranh giới "gợi ý" vs "đáp án", và cần có AI Support Log để audit.
- Use case #1 (pre-submit review) giải quyết pain rõ ràng nhất: học viên nộp bài thiếu sót, coach phải reject hoặc chấm thấp. Nếu học viên tự bắt được trước, chất lượng bài nộp tăng ngay.
- Use case #7 (tiền kiểm rubric) gần giống #1, nhưng #1 tập trung vào "flag thiếu sót nghiêm trọng" còn #7 là "checklist toàn bộ rubric". Trong pilot nhỏ, nên gộp #1 và #7.

## Câu hỏi mở (mang sang bước chọn Quick Win)

- Nếu AI review bài nộp trước khi submit mà vẫn bỏ sót lỗi, học viên có đổ lỗi cho AI không?
- Học viên có thói quen "chạy qua" checklist tự kiểm tra không, hay họ vẫn nộp luôn?
- Làm sao đảm bảo hint bot không vô tình đưa ra đáp án (vi phạm Red Flag #1)?

---

## Trước khi sang `2-quick-win.md`

Tự hỏi những câu sau — không cần đánh dấu ô:

- Cả nhóm phát biểu lại Big Ask giống nhau, không cần nhìn card?
- Có 5–8 use case dạng "AI làm X cho ai để Y"?
- Có ≥4 use case thật sự độc lập?
- Nhóm KHÔNG còn ý định pitch "build cả platform"?

Sau bước này, mở `2-quick-win.md` — chấm điểm chọn 1 lát cắt làm trước.

*Liên quan: handbook §A1+§A2 · `prompts/01-breakdown.md` · `00-context.md`*
