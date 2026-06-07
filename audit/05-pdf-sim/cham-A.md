# CHẤM BÀI LÀM A — EC208 (mô phỏng phòng thi)

> **Bối cảnh:** Thí sinh 0 kiến thức, chỉ dùng tờ cheat sheet PDF (bản nén chép tay từ `ban-dai-de-hoc.md`).
> **Chuẩn chấm:** Section 8A "Keywork" (đáp án giảng viên) + `ban-dai-de-hoc.md` (đáp án chi tiết C1–C10).
> **Thang điểm mỗi câu:** định nghĩa đúng (3đ) · quy trình/ý chính đủ (3đ) · công thức/tính đúng nếu có (2đ) · ví dụ TMĐT (1đ) · kết luận (1đ).

---

## Bảng chấm chi tiết

| Câu | ĐN (3) | Ý chính (3) | CT/Tính (2) | VD (1) | KL (1) | Tổng | Loại |
|-----|--------|-------------|-------------|--------|--------|------|------|
| 1   | 3      | 3           | — (gộp vào ý) | 1    | 1      | **9** | OK |
| 2   | 3      | 3           | — (gộp vào ý) | 1    | 1      | **9** | OK |
| 3   | 3      | 3           | — (n/a)       | 0.5  | 1      | **8.5** | OK |
| 4   | 3      | 3           | 2 (cấu trúc cấp 1–2 đúng) | 1 | 1 | **10** | OK |
| 5   | 3      | 3           | 2 (3 quan hệ đúng) | 1 | 1 | **10** | OK |
| 6   | 3      | 3           | 2 (TE=7, σ≈1,67 đúng) | 1 | 1 | **10** | OK |
| 7   | 3      | 3           | 2 (float=0 trên găng) | 1 | 1 | **10** | OK |
| 8   | 3      | 3           | — (n/a)       | 1    | 1      | **9** | OK |
| 9   | 3      | 3           | 2 (PV/EV/AC số đúng) | 1 | 1 | **10** | OK |
| 10  | 3      | 3           | 2 (CPI=0,8; SPI=0,89 đúng) | — (gộp) | 1 | **9** | OK |

**Điểm trung bình 10 câu = 9.45 / 10**

---

## Nhận xét từng câu

### Câu 1 — Product vs Project scope (9/10) — OK
Phân biệt đúng cốt lõi: Product = "sản phẩm CÓ GÌ", Project = "VIỆC phải làm". Đủ 2 ví dụ TMĐT (giỏ hàng/MoMo ở Product; thiết kế/code/test/đào tạo ở Project). Kết luận "chốt cả hai từ đầu" + mẹo nhớ nhà-ở khớp đáp án C1. Trừ nhẹ: ví dụ Product gắn "MoMo" mà thí sinh không chắc nghĩa (ghi chú đã trung thực, không bịa) — không sai về bản chất.

### Câu 2 — In/Out-scope MVP (9/10) — OK
Hai danh sách In/Out trùng khớp tuyệt đối với C2 (In: trang sản phẩm, giỏ hàng, thanh toán, quản lý đơn, đăng nhập; Out: app điện thoại, tích điểm, đa ngôn ngữ, AI gợi ý). Kết luận đúng mục đích ("khách hết cãi tưởng có"). Đầy đủ.

### Câu 3 — WBS + chống scope creep (8.5/10) — OK
Định nghĩa WBS (cây phân rã), quy tắc 100%, định nghĩa scope creep, và cơ chế chống creep qua Change Request — tất cả khớp C3 và 8A. Trừ 0.5 ở mục ví dụ TMĐT: tờ giấy không cho ví dụ riêng cho ô này, thí sinh chỉ nêu ý chung ("ngoài WBS thì không làm, muốn thêm phải CR") thay vì một ví dụ shop cụ thể. Đây là giới hạn của sheet, không phải lỗi thí sinh, nhưng vẫn ảnh hưởng nhẹ điểm ví dụ.

### Câu 4 — WBS cấp 1–2 (10/10) — OK
Chép đúng mẫu cấp 1 (Checkout/Payment/Order/QLDA) và cấp 2 (1.1, 1.2…), khớp C4. Cấu trúc cây đúng yêu cầu đề. Suy luận "Order management = Đơn hàng" và "QLDA = Quản lý dự án" đều chính xác (ghi chú trung thực là "đoán nhẹ" nhưng kết quả đúng).

### Câu 5 — Activity list + FS/SS/FF (10/10) — OK
Định nghĩa activity list đúng. Cả 3 quan hệ FS/SS/FF định nghĩa chuẩn kèm ví dụ (code→test; vừa code vừa viết tài liệu; viết mô tả→duyệt) — khớp C5. Hiểu đúng quy ước F=Finish, S=Start. Kết luận đúng (đa số TMĐT là FS).

### Câu 6 — PERT TE và σ (10/10) — OK
Đủ định nghĩa O/M/P, hai công thức `TE=(O+4M+P)/6` và `σ=(P−O)/6` đúng 8A. Tự bấm lại tính toán: TE = 42/6 = 7; σ = 10/6 ≈ 1,67 — đều chính xác. Diễn giải ý nghĩa TE (thời gian dự kiến) và σ (độ rủi ro/khó đoán) đúng. Hoàn hảo.

### Câu 7 — Critical path + float/slack (10/10) — OK
Định nghĩa đường găng (chuỗi dài nhất, quyết định ngày xong, trễ 1→trễ 1) và float (số ngày được trễ, găng = 0) đều khớp C7 + 8A. Ví dụ chuỗi găng + việc "viết tài liệu" có float 3 ngày đúng. Đề hỏi "float/slack"; sheet chỉ ghi "Float" nên thí sinh đoán slack = float — **đoán này ĐÚNG** (C7 chi tiết ghi rõ "Float (Slack)"). Không trừ điểm vì kết quả khớp đáp án.

### Câu 8 — Fast-tracking vs crashing (9/10) — OK
Phân biệt đúng: fast-track = làm song song (rủi ro LÀM LẠI, không tốn tiền); crash = thêm người/giờ (TỐN TIỀN, hiệu quả biên giảm). Nêu đúng thứ tự ưu tiên (fast-track trước, crash sau, chỉ trên task găng) và rủi ro đi kèm — khớp C8. Đầy đủ.

### Câu 9 — EVM 3 câu hỏi + PV/EV/AC (10/10) — OK
Ba câu hỏi EVM đúng (phải làm bao nhiêu / làm được bao nhiêu / tiêu bao nhiêu). Gắn đúng PV=45tr (kế hoạch), EV=40tr (việc xong theo giá kế hoạch), AC=50tr (tiền thật) — khớp C9 và ví dụ số xuyên suốt. BAC thí sinh không chắc nhưng hiểu đúng qua ví dụ (100tr); không phải nội dung chính của câu nên không trừ.

### Câu 10 — CPI<1/SPI<1 + 2 hành động (9/10) — OK
Công thức `CPI=EV/AC`, `SPI=EV/PV` đúng; tính CPI=40/50=0,8 và SPI=40/45≈0,89 chính xác. Diễn giải đúng (CPI<1 = tiêu lố; SPI<1 = chậm) kèm quy ước "=1 chuẩn, <1 xấu, >1 tốt". Hai hành động PM khớp C10: (1) tìm nguyên nhân + fast-track/crash task găng; (2) cập nhật EAC + báo sếp. EAC chép nguyên không hiểu sâu nhưng đúng.

---

## Kết luận thí nghiệm (góc nhìn chất lượng cheat sheet)

- **KHÔNG có câu nào dưới 8 điểm** → không phát sinh phân loại lỗi SHEET_THIEU / SHEET_KHO_HIEU / THI_SINH.
- Cheat sheet PDF (bản nén từ `ban-dai-de-hoc.md`) **đủ và rõ** cho toàn bộ 10 câu phạm vi Scope–Schedule–EVM. Người 0 kiến thức tra cứu và tái hiện đúng đáp án giảng viên ở mọi câu.
- Các "đoán nhẹ" mà thí sinh tự khai (slack=float, QLDA=Quản lý dự án, Order=Đơn hàng, BAC) đều **trùng đáp án** — chứng tỏ chú thích tiếng Việt + ví dụ shop giúp suy luận an toàn.
- Điểm yếu duy nhất (nhẹ): Câu 3 thiếu ví dụ TMĐT riêng cho mục WBS-chống-creep do sheet không cấp ví dụ ô này. Đề xuất bổ sung 1 ví dụ shop vào ô WBS để đạt 10/10.

**Trung bình: 9.45/10.**
