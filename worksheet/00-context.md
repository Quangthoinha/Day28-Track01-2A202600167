---
title: 00 — Context (bối cảnh nhóm + track)
section: Day 28 — điền 1 lần đầu buổi, dùng lại cho mọi lần hỏi AI
format: Nhóm 4
time: Điền ~5 phút đầu buổi
---

# 00-context.md — Context nhóm + track

File này điền 1 lần đầu buổi. Mỗi lần hỏi AI thì paste vào đầu chat trước.

---

## 1. Bối cảnh AI20k (đọc, không sửa)

Khóa AI Thực Chiến có khoảng 500 học viên (sinh viên năm cuối + người đi làm), đang chuẩn bị cho 6 tuần thực chiến sau Day 28. Lab này của track Product (~80 học viên, nhóm 3 nhưng tụi em là nhóm 4). Các hoạt động nằm trên Discord, LMS, lớp live, lab, nộp bài, coaching.

Lãnh đạo muốn xây AI20k Learning OS — hệ công cụ AI hỗ trợ học và vận hành khóa. Nhưng vì quy mô ~500 người nên không thể build hết cùng lúc. Mỗi nhóm nhận 1 track, tách nhỏ, chọn Quick Win rồi viết AI Pilot Plan.

Việc này đúng là việc PM/PO AI làm ngoài doanh nghiệp thật: stakeholder giao một công cụ AI quá lớn, mình phải tách nhỏ, chọn đúng phần làm trước.

---

## 2. Track của nhóm (điền sau khi nhận track card)

- **Track số / tên**: Track 3 — AI Lab Copilot
- **Big Ask — chép nguyên văn từ track card**:

```text
AI hỗ trợ học viên làm lab/code/bài tập: gợi ý bước tiếp theo, debug, review trước khi nộp — nhưng KHÔNG làm hộ bài.
```

- **Công cụ lớn này phục vụ ai**: Học viên, lab coach, instructor
- **2 Red Flag đáng lo nhất**:
  1. AI làm hộ bài, học viên không học
  2. Feedback chung chung không bám rubric

---

## 3. Ràng buộc mọi track phải tôn trọng (đọc, không sửa)

- **Privacy** — data học viên/submission nhạy cảm; trong lab dùng data mẫu/giả định.
- **Human review** — output rủi ro cao phải có người review.
- **Citation** — trả lời dựa trên tài liệu khóa thì phải có nguồn.
- **Budget nhỏ** — ưu tiên tool/API có sẵn, prototype nhanh.
- **Formative ≠ summative** — feedback AI là formative, chưa phải điểm chính thức.
- **Adoption** — tool không ai dùng = $0 giá trị dù accuracy 99%.
- **Pilot đủ nhỏ** — chạy được trong bối cảnh khóa hiện tại.

---

## 4. Ghi chú thêm (tùy nhóm)

- Tụi em định chạy pilot cho khoảng 30 học viên track Product làm lab D28.
- Dùng bài nộp D28 cũ (ẩn danh) và rubric có sẵn làm data mẫu.
- Quick Win tụi em chọn: review bài nộp trước khi submit theo rubric — flag những chỗ hay bị thiếu (chỉ số, ngân sách, exit criteria).
- Hạn chót nộp repo: cuối ngày hôm nay.

---

## Mẹo dùng file này

Đầu buổi: điền mục 2 (+ mục 4 nếu cần). Mục 1 và 3 chỉ để đọc.

Mỗi lần mở AI ở một bước: paste nguyên file này vào đầu chat trước. Chọn prompt trong ../prompts/ hợp bước đang làm, chỉnh lại theo track. Đọc kỹ bản nháp AI ra → sửa cho đúng context nhóm → lưu vào đúng file worksheet/.
