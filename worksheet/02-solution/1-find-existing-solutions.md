---
artifact: 5 — Solution Approach (phần khám phá)
bai-tap: Solution — tìm lời giải đã có sẵn trước khi tự xây
phase: Double Diamond vòng 2 · ◇ giãn (mở hết lựa chọn, chưa chốt)
time: ~8 phút (xem deck để biết khung giờ chính xác trong buổi)
input: 01-frame/3-FINAL-problem-framing.md · 00-context.md · prompts/04-find-solutions.md
nop-cuoi: Không — file trung gian (bản chốt ở 2-FINAL-solution.md)
---

# 1 — Find existing solutions (đừng xây lại từ số 0)

Mục tiêu: trước khi quyết Build / Buy / Boost / Partner, nhóm phải biết bài này đã có ai giải ở chỗ khác chưa, và họ giải bằng cách nào. Đây là nửa "giãn ra" của [Double Diamond](https://www.thefountaininstitute.com/blog/what-is-the-double-diamond-design-process) vòng 2 — mở hết các lời giải đang tồn tại, chưa chốt cái nào.

Lý do làm bước này: đây là chỗ nhiều nhóm hỏng mà không biết. Hỏng vì nhảy thẳng vào "tự build" cho oai, trong khi 80–90% nhu cầu nội bộ chỉ cần Boost hoặc Buy. Hỏng vì không hỏi "ai làm rồi" nên đi lại từ số 0. Gần như bài nào cũng đã có người giải ở một ngành khác — không thấy thì phí cả pilot.

Quy tắc: **không có nguồn = giả định.** Mỗi cái AI/web nói ra, hỏi lại "lấy ở đâu?". Không chỉ được nguồn thì đánh dấu 🧮 (giả định để giảng), đừng xài như fact.

## Bước 0 — Bài này thực ra là dạng bài gì? (2 phút)

Bỏ context AI20k sang một bên. Mô tả Quick Win của nhóm như một bài toán chung — không có chữ "học viên / coach / Discord". Vài ví dụ cho dễ hình dung:

- "câu hỏi của user → câu trả lời kèm nguồn" → đây là bài Q&A có citation
- "một đống văn bản lộn xộn → data có cấu trúc" → bài extraction
- "bài nộp → nhận xét theo rubric" → bài rubric grading

Dạng bài (the pattern) đó gần như chắc chắn đã có người làm ở ngành khác. Tìm ra dạng bài → tìm ra người đã giải nó.

- **Quick Win của nhóm, viết lại thành 1 dạng bài chung (không có chữ domain)**:
  "Rubric-based pre-submission review: so khớp văn bản deliverable với checklist đánh giá để flag thiếu sót trước khi người dùng hoàn tất."
- **Input → output thực chất là gì**:
  Input: văn bản bài nộp (markdown) + rubric dạng bảng (các mục bắt buộc).
  Output: danh sách flag (thiếu mục X, cần bổ sung Y) kèm trích dẫn mục rubric tương ứng.
- **Ràng buộc không bỏ được (lấy từ `00-context.md`)**:
  Budget nhỏ; output cần citation trích mục rubric; có người review output rủi ro cao; không dùng làm điểm chính thức (formative).

## Trong ~8 phút này, nhóm sẽ làm 3 việc

Gọi tên dạng bài. Sau đó chạy 4 tầng deep research "ai giải dạng bài này rồi" — tầng sau lấy kết quả tầng trước làm input. Cuối cùng rút về 2–3 hướng khả thi, đánh dấu nguồn.

---

## Phần A — Deep research: ai giải dạng bài này rồi, giải sao?

Không phải gõ 1 câu vào AI rồi chép. Chạy 4 tầng, **tầng sau lấy kết quả tầng trước làm input**. Khung câu lệnh ở `prompts/04-find-solutions.md`.

Câu hỏi phụ (tự trả lời — viết ra cái nhóm *tìm thấy*, không phải cái nhóm *đoán*):

- Dạng bài này giống bài nào ở một ngành hoàn toàn khác?
- Hướng nào AI gợi ý mà nhóm **không kiểm được nguồn** — vậy có nên tin không?
- Một ca thất bại của người đi trước dạy nhóm tránh đúng điều gì?
- Nhóm "đi từ mức mấy" — kế thừa được gì để khỏi bắt đầu từ 0?

### Trả lời — điền theo 4 tầng

| Tầng | Hỏi AI/web câu gì | Tìm được gì | Nguồn / 🧮 nếu là giả định |
|---|---|---|---|
| 1 · Map | "Dạng bài 'pre-submission rubric review' thường giải bằng những hướng nào? 4–6 hướng, mỗi hướng khi nào nên dùng." | 1) Rule-based checklist (regex/template matching). 2) NLP heuristic (keyword matching). 3) LLM zero-shot prompt. 4) LLM few-shot + rubric embedding. 5) RAG với rubric + bài mẫu. | 🧮 Tổng hợp từ phân tích pattern edtech (nguồn chưa kiểm chứng độc lập) |
| 2 · Tiền lệ | "Đội nào (ngành bất kỳ) đã làm pre-submission rubric review ở quy mô tương tự? Họ làm cách nào?" | - Turnitin / Gradescope: Gradescope dùng ML chấm theo rubric, nhưng post-submission. Turnitin kiểm tra đạo văn, không rubric. <br>- EssayGrader.ai, CoGrader: dùng GPT-4 để chấm essay theo rubric giáo viên tự nhập, output gợi ý sửa. <br>- Khan Academy: formative feedback từng bước nhưng không dùng rubric tùy chỉnh. | Gradescope (turnitin.com), EssayGrader.ai (website), Khan Academy (public product). 🧮 Chi tiết kỹ thuật bên trong là suy luận. |
| 3 · Phản chứng | "Ca nào làm AI rubric grading thất bại? Nguyên nhân gốc là cách làm hay chuyện khác?" | - 🧮 Edtech startup (tên ẩn) bị giáo viên từ chối vì AI flag quá nhiều false positive (đánh dấu "thiếu" khi học sinh viết dưới dạng khác). <br>- 🧮 Một trường đại học thử nghiệm AI chấm essay, học sinh "game" rubric bằng cách chèn đủ từ khóa nhưng nội dung rỗng. <br>- 🧮 Nguyên nhân gốc: AI không hiểu ngữ cảnh bài viết mở, chỉ kiểm tra surface-level checklist. | 🧮 Các ca thất bại từ tổng hợp báo cáo ngành edtech (nguồn chưa trích dẫn cụ thể). |
| 4 · Thu hẹp | "Với ràng buộc [budget nhỏ · có người review · cần citation · formative], hướng nào khả thi cho pilot 3 tuần?" | 1) Boost: LLM (GPT-4o/Claude) + rubric D28 few-shot + 5–10 bài mẫu calibration. Chi phí thấp, linh hoạt, cần coach review. <br>2) Buy: EssayGrader.ai API — có sẵn, nhưng rubric phải map lại, không chắc hỗ trợ tiếng Việt/tiếng Anh lẫn lộn. <br>3) Partner: Hợp tác đội Edtech — chậm, không kịp pilot 3 tuần. | 🧮 Ước tính chi phí và timeline dựa trên kinh nghiệm triển khai LLM nội bộ. |

---

## Phần B — Rút về 2–3 hướng khả thi

Câu hỏi phụ:

- Hướng nào *kế thừa được nhiều nhất* từ người đã làm?
- Hướng nào nghe hay nhưng nhóm **không có nguồn** để tin?

### Trả lời

| Hướng giải khả thi | Ai làm rồi (gần bài mình nhất) | Nguồn / 🧮 | Hợp ràng buộc `00-context`? |
|---|---|---|---|
| **Boost**: LLM + rubric few-shot + bài mẫu calibration | EssayGrader.ai (dùng GPT-4 + rubric tùy chỉnh); CoGrader (tương tự). Nhóm sẽ tự triển khai pattern này với rubric D28. | 🧮 Pattern xác nhận từ website EssayGrader.ai và CoGrader; chi tiết triển khai là suy luận. | Có — budget thấp (API LLM), cần coach calibrate, citation qua trích mục rubric. |
| **Buy**: EssayGrader.ai API | EssayGrader.ai đã có sẵn sản phẩm. | essaygrader.ai (website công khai). | Không chắc — rubric D28 có cấu trúc đặc thù (các mục tiếng Việt lẫn tiếng Anh); không rõ API có hỗ trợ đủ linh hoạt không. Chi phí subscription có thể vượt budget nhóm. |
| **Build**: Tự train NLP model riêng | Không có tiền lệ gần ở quy mô 3 tuần. | 🧮 | Không — tốn thời gian, tốn data, không kịp pilot. |

**"Đi từ 5 lên" — nhóm kế thừa cụ thể cái gì** (1–2 câu):

```text
Nhóm kế thừa pattern từ EssayGrader.ai / CoGrader: dùng LLM sẵn có + rubric tùy chỉnh + few-shot examples để tạo feedback định hướng.
Không cần xây model riêng. Điểm khác biệt: nhóm chỉ flag "thiếu" chứ không chấm điểm, và bắt buộc citation trích mục rubric để tránh feedback chung chung.
```

---

## Phát hiện ban đầu

- Hầu hết công cụ edtech hiện có (Gradescope, Turnitin) tập trung vào post-submission hoặc đạo văn. Pre-submission rubric review chưa phổ biến, nên nhóm sẽ dùng Boost thay vì Buy.
- Ca thất bại quan trọng nhất: false positive (AI flag nhầm). Giải pháp là bắt buộc human review ở phase đầu và giới hạn scope AI chỉ flag "thiếu hoàn toàn" chứ không đánh giá chất lượng ngầm.
- "Game rubric" là rủi ro nhưng ít nguy hiểm trong pilot này vì AI chỉ flag, không chấm điểm.

## Câu hỏi mở (mang sang bước chốt)

- Nếu EssayGrader.ai thay đổi giá hoặc API, nhóm có dễ dàng chuyển sang LLM khác không?
- Bao nhiêu bài mẫu few-shot là đủ để AI hiểu rubric D28 mà không bị overfit?
- Làm sao đo "false positive rate" một cách khách quan?

---

## Trước khi sang `2-FINAL-solution.md`

Tự hỏi những câu sau — không cần đánh dấu ô:

- Gọi được dạng bài trong 1 câu, không còn chữ domain?
- Đủ 4 tầng deep research, tầng nào cũng có kết quả?
- Mỗi kết quả có nguồn, hoặc đánh dấu 🧮 nếu là giả định?
- Rút về 2–3 hướng + nói được "đi từ 5 lên" cái gì?

Hàng nào chưa xong → quay lại Phần A, đừng sang bước chốt vội.

Sau bước này, mở `2-FINAL-solution.md` — chốt Build/Buy/Boost/Partner + data & ai review + bản vẽ trực quan (đây là bản nộp của phase này).

*Liên quan: handbook §A5 · `prompts/04-find-solutions.md` · `00-context.md`*
