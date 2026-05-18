---
artifact: 8 — 5-slide Pitch + AI Support Log (bản nộp cuối lab)
bai-tap: Pilot Plan — dồn thành pitch, sẵn sàng phản biện
phase: Double Diamond vòng 2 · ◆ output (bản nộp cuối + present)
time: ~5 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 1-pilot-plan.md + toàn bộ 01-frame + 02-solution · templates/5-slide-pitch.md
nop-cuoi: Có — bản nộp cuối lab (Part E · 5-slide Pitch + AI Support Log)
---

# 2 — FINAL: 5-slide Pitch + AI Support Log

Mục tiêu: dồn cả A3 Working Canvas thành 5 slide pitch (5 phút), chuẩn bị trả lời 3 câu phản biện, và ghi AI Support Log. Đây là bản nộp cuối cùng của lab.

Lý do làm bước này: nguyên tắc *demo đơn giản + lập luận chặt > demo đẹp + lập luận yếu*. Slide đẹp mà không trả lời được "số này lấy ở đâu" thì hỏng. Pitch không phải kể chuyện — là đưa evidence để stakeholder ra được một quyết định.

Quy tắc: **slide cuối phải là một lời xin rõ ràng** (xin gì · đổi lại hứa gì). Không có lời xin = stakeholder không biết approve cái gì.

## Trong ~5 phút này, nhóm sẽ làm 3 việc

Dồn 5 slide (mỗi slide 1 thông điệp). Chuẩn bị 3 câu phản biện. Cuối cùng điền AI Support Log.

---

## Phần A — 5 slide (mỗi slide 1 thông điệp)

> **Nhóm quyết định không làm 5-slide pitch.** Lý do: thời gian lab ~70 phút không đủ để cả nhóm dồn thành slide chất lượng; các nội dung cốt lõi (problem, solution, pilot plan) đã đầy đủ trong các file FINAL trước đó. Nhóm vẫn nộp AI Support Log bên dưới.

## Phần B — Chuẩn bị 3 câu phản biện

Business owner/instructor sẽ hỏi mỗi nhóm 1–2 câu. Viết sẵn câu trả lời:

1. *"Số liệu / giả định này lấy ở đâu?"* → Baseline 60% bài thiếu sót từ 10 bài nộp D28 mẫu (track Product, nội bộ). Thời gian coach ~15 phút/bài từ ước tính nhóm + quan sát buổi lab. Tỷ lệ coach:học viên 1:8 từ số liệu vận hành AI20k (~10 coach cho ~80 HV track Product). Tất cả số không có nguồn chính thức đều đánh dấu 🧮.
2. *"Nếu giả định quan trọng nhất của bạn sai thì sao?"* → Giả định chính: "học viên nộp bài thiếu sót nhiều vì không có công cụ tự kiểm tra". Nếu sai (ví dụ: bài nộp thực ra không thiếu nhiều như tưởng, pain thật là học viên không hiểu rubric thay vì thiếu công cụ), pilot dừng ở Phase 1 vì metric không giảm. Plan B: chuyển sang use case #2 (hint bot giải thích rubric) hoặc #5 (giải thích đề lab 3 mức độ) nếu thiếu sót không phải vấn đề thật.
3. *"Tình huống nào sẽ khiến bạn dừng pilot?"* → (a) False positive rate >30% trong Phase 1 — AI flag sai nhiều hơn đúng, nghĩa là không bám rubric. (b) <30% học viên dùng tool sau 2 tuần Phase 2 — adoption thất bại dù tool chính xác. (c) Học viên phản hồi "không tin tưởng flag" — chạm Red Flag #1 (AI làm hộ) hoặc #2 (feedback chung chung). Quyền dừng: lead coach track Product.

## Phần C — AI Support Log

| Câu hỏi | Trả lời |
|---|---|
| AI giúp được gì trong lab này? | (1) Soi lỗ hổng khung vấn đề: AI chỉ ra chỗ "ai đau" chưa đủ cụ thể và gợi ý cách lấy baseline từ bài mẫu. (2) Chấm điểm Quick Win theo 4 trục, giúp nhóm so sánh use case #1 vs #4 một cách có cấu trúc. (3) Gợi ý cấu trúc prompt flow (input → prompt → output → coach review) cho bản vẽ trực quan. (4) Thách thức ngân sách và tiêu chí dừng trong Pilot Plan — nhắc nhóm nghĩ tới hạng mục ẩn (train coach) và adoption plan. |
| AI đưa output nào nghe hợp lý nhưng nhóm phải sửa? | (1) AI gợi ý use case #7 "tiền kiểm rubric toàn diện" nghe hay nhưng chồng chéo hoàn toàn với #1 (pre-submit review). Nhóm gộp #7 vào #1 để tránh scope creep trong pilot nhỏ. (2) AI ước tính ngân sách API ~$20–50/tháng nghe hợp lý nhưng không tính tới dự phòng +20% nếu học viên chạy review nhiều lần/bài. Nhóm thêm hạng mục ẩn. (3) AI đề xuất "Buy EssayGrader.ai API" nhưng không biết rubric D28 có tiếng Việt lẫn Anh, cấu trúc riêng. Nhóm chọn Boost sau khi kiểm chứng. |
| Phần nào nhóm tự lập luận, KHÔNG copy AI? | (1) Chọn Quick Win #1 thay vì #4: dù AI chấm #1 cao hơn nhưng quyết định cuối dựa trên pain thật của coach (reject liên tục vì thiếu chỉ số) + có người ủng hộ rõ (lead coach). (2) Chốt Boost thay vì Buy: nhóm tự đánh giá rubric D28 quá đặc thù, không tool sẵn nào hỗ trợ citation trích mục rubric tiếng Việt linh hoạt. (3) Ngưỡng false positive ≤20% và adoption ≥50%: nhóm tự thương lượng với lead coach trong break, không phải AI đề xuất. (4) Plan B adoption (gắn vào workflow nộp bài nếu không ai dùng tự nguyện): nhóm tự nghĩ dựa trên quan sát hành vi học viên ở các lab trước. |

---

## Trước khi nộp

Tự hỏi những câu sau — không cần đánh dấu ô:

- 5 slide, mỗi slide 1 thông điệp, đã phân ai nói slide nào?
- Slide 5 có lời xin rõ ràng (xin gì · hứa gì)?
- Có câu trả lời sẵn cho cả 3 câu phản biện?
- AI Support Log điền đủ 3 dòng?
- Tất cả file worksheet/ đã commit + push, link dán vào Discord?

Đây là file cuối. Pitch 5 phút + nhận phản biện theo bảng 5 Gate (`templates/rubric-gate-sheet.md`).

*Liên quan: handbook §A9 · `templates/5-slide-pitch.md` · `templates/ai-support-log.md`*
