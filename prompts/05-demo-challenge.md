# Prompt 05 — AI hỗ trợ THIẾT KẾ artifact trực quan / prototype

**Dùng khi**: `worksheet/02-solution/2-FINAL-solution.md` — nhóm cần ý tưởng cho artifact trực quan nhỏ, validate được, không cần engineer.

**Công cụ**: ChatGPT / Claude / Gemini.

---

## Trước khi mở ChatGPT — 2 phút tự nghĩ

Đợt trước có nhóm vẽ mockup đẹp nhưng stakeholder không hiểu flow vì thiếu bước "user bấm gì". Artifact để validate, không phải để gây ấn tượng.

Tự trả lời trước:

- Artifact để **VALIDATE** (học được gì) — không phải để **GÂY ẤN TƯỢNG** (khen đẹp).
- Nhóm cần stakeholder *nhìn* rồi nói "đúng/sai" — không cần "đẹp".
- Nhắc lại: trực quan hóa **bắt buộc** (Cổng 4); demo chạy được chỉ là điểm cộng.

---

## Prompt gợi ý

```
Quick Win của nhóm tôi (khóa học AI20k, track [TÊN TRACK]):
- Mô tả ngắn: [QUICK WIN LÀM GÌ]
- Cách làm đã chọn: [BUILD/BUY/BOOST/PARTNER]
- Người dùng: [AI, LÀM GÌ VỚI TOOL]
- Thời gian có để phác trong lab: rất ngắn (vài phút), chỉ vẽ tay/ASCII/bảng.

Giúp tôi THIẾT KẾ artifact trực quan THÔNG MINH (không vẽ hộ, gợi ý cấu trúc):
1. Trong 5 dạng sau, dạng nào hợp Quick Win của tôi NHẤT và vì sao:
   mockup 3 màn hình / luồng người dùng before-after / luồng prompt / luồng agent / ví dụ vào-ra?
2. Phiên bản tối giản: user làm gì → tool trả gì? (tối đa 3 bước)
3. KHÔNG cần gì cho bản phác này? (thứ nghe hay nhưng chưa cần để stakeholder hiểu flow)
4. Nên đặt điểm CON NGƯỜI REVIEW ở đâu trong flow (output rủi ro cao)?
5. Sau khi chiếu artifact, tôi nên hỏi stakeholder gì để VALIDATE
   (không phải "có hay không" mà "đúng không / thiếu gì / sai chỗ nào")?
6. Input nào sẽ làm flow này LỘ ĐIỂM YẾU? (chuẩn bị trước câu trả lời)
```

---

## Sau khi AI trả lời — đừng tin ngay

Soi lại:

- "Bản tối giản" có **thật sự nhỏ** không, hay vẫn quá nhiều thứ?
- Dạng artifact AI đề xuất có hợp Quick Win không, hay chọn vì dễ vẽ?
- Câu hỏi validate AI gợi ý có **giúp học được** không, hay chỉ "câu khen"?
- Điểm con người review — có đặt đúng chỗ output rủi ro cao không?

---

## Tại sao AI có thể sai ở đây

Artifact **đẹp ≠ tốt**. Tốt = stakeholder hiểu flow + nói được đúng/sai.
KHÔNG vẽ artifact trước khi biết **cần validate gì**. Artifact không có câu hỏi = phí.
AI không biết stakeholder AI20k *thật sự* quan tâm gì — nhóm tự chọn câu hỏi validate.
Nếu trả lời theo tài liệu khóa học, artifact nên cho thấy chỗ **dẫn nguồn / nói "không biết"**.
